// PipelineC - extends PipelineB.
// Same doxygen build as B, but this time we ask doxygen to write a warnings
// log, then clone the python parser (RepoC) and turn that log into a CSV.
//
// Required Jenkins plugins:
//   - Pipeline (workflow-aggregator)
//   - Git
// Required tools on the executor:
//   - doxygen, python3, pip, git, tar, sed, sh

pipeline {
    agent any

    environment {
        REPO_A_URL = 'https://github.com/jenwitv-jpg/grpc.git'
        REPO_C_URL = 'https://github.com/jenwitv-jpg/doxygen-warnings-parser.git'
        REPO_A_DIR = 'repoA'
        REPO_C_DIR = 'repoC'
        DOXYFILE   = 'Doxyfile'
        WARN_LOG   = 'doxygen-warnings.log'
    }

    stages {

        stage('Checkout repoA') {
            steps {
                sh '''
                    rm -rf "${REPO_A_DIR}"
                    git clone --depth 1 "${REPO_A_URL}" "${REPO_A_DIR}"
                '''
            }
        }

        stage('Configure doxygen') {
            steps {
                dir("${REPO_A_DIR}") {
                    sh '''
                        doxygen -g ${DOXYFILE}

                        # input + recursion
                        sed -i 's|^INPUT[ \\t]*=.*|INPUT = src|'                     ${DOXYFILE}
                        sed -i 's|^RECURSIVE[ \\t]*=.*|RECURSIVE = YES|'             ${DOXYFILE}

                        # HTML only - turn every other format off
                        sed -i 's|^GENERATE_HTML[ \\t]*=.*|GENERATE_HTML = YES|'     ${DOXYFILE}
                        sed -i 's|^GENERATE_LATEX[ \\t]*=.*|GENERATE_LATEX = NO|'    ${DOXYFILE}
                        sed -i 's|^GENERATE_RTF[ \\t]*=.*|GENERATE_RTF = NO|'        ${DOXYFILE}
                        sed -i 's|^GENERATE_XML[ \\t]*=.*|GENERATE_XML = NO|'        ${DOXYFILE}
                        sed -i 's|^GENERATE_MAN[ \\t]*=.*|GENERATE_MAN = NO|'        ${DOXYFILE}
                        sed -i 's|^GENERATE_DOCBOOK[ \\t]*=.*|GENERATE_DOCBOOK = NO|' ${DOXYFILE}

                        # send warnings to a file - this is the only real diff
                        # versus PipelineB. QUIET=YES keeps the build log readable.
                        sed -i 's|^WARNINGS[ \\t]*=.*|WARNINGS = YES|'               ${DOXYFILE}
                        sed -i "s|^WARN_LOGFILE[ \\t]*=.*|WARN_LOGFILE = ${WARN_LOG}|" ${DOXYFILE}
                        sed -i 's|^QUIET[ \\t]*=.*|QUIET = YES|'                     ${DOXYFILE}
                    '''
                }
            }
        }

        stage('Run doxygen') {
            steps {
                dir("${REPO_A_DIR}") {
                    sh 'doxygen ${DOXYFILE}'
                }
            }
        }

        stage('Checkout repoC') {
            steps {
                sh '''
                    rm -rf "${REPO_C_DIR}"
                    git clone --depth 1 "${REPO_C_URL}" "${REPO_C_DIR}"
                '''
            }
        }

        stage('Install python deps') {
            steps {
                // parser.py uses the python standard library only, but if a
                // future revision needs extra modules we install them here.
                // requirements-dev.txt is intentionally skipped (pytest is for
                // local testing, not for running the parser in CI).
                sh '''
                    if [ -f "${REPO_C_DIR}/requirements.txt" ]; then
                        python3 -m pip install --user -r "${REPO_C_DIR}/requirements.txt"
                    else
                        echo "no runtime requirements.txt - parser uses stdlib only"
                    fi
                '''
            }
        }

        stage('Parse warnings log') {
            steps {
                sh '''
                    python3 "${REPO_C_DIR}/parser.py" \\
                        "${REPO_A_DIR}/${WARN_LOG}" \\
                        -o warnings.csv
                '''
            }
        }

        stage('Package & archive') {
            steps {
                sh 'tar -czf doc.tar.gz -C "${REPO_A_DIR}" html'
                archiveArtifacts(
                    artifacts: 'doc.tar.gz, warnings.csv, repoA/doxygen-warnings.log',
                    fingerprint: true,
                )
            }
        }
    }
}
