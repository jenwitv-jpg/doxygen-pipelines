// PipelineB - build doxygen HTML docs from the grpc fork (RepoA)
//
// Required Jenkins plugins:
//   - Pipeline (workflow-aggregator)
//   - Git
// Required tools on the executor:
//   - doxygen   (https://www.doxygen.nl)
//   - git, tar, sed, sh (standard on any linux node)

pipeline {
    agent any

    environment {
        REPO_URL = 'https://github.com/jenwitv-jpg/grpc.git'
        REPO_DIR = 'repoA'
        DOXYFILE = 'Doxyfile'
    }

    stages {

        stage('Checkout repoA') {
            steps {
                // shallow clone - grpc is huge and we only need the source tree
                sh '''
                    rm -rf "${REPO_DIR}"
                    git clone --depth 1 "${REPO_URL}" "${REPO_DIR}"
                '''
            }
        }

        stage('Configure doxygen') {
            steps {
                dir("${REPO_DIR}") {
                    sh '''
                        doxygen -g ${DOXYFILE}

                        # only document the src/ subtree
                        sed -i 's|^INPUT[ \\t]*=.*|INPUT = src|'                     ${DOXYFILE}
                        sed -i 's|^RECURSIVE[ \\t]*=.*|RECURSIVE = YES|'             ${DOXYFILE}

                        # HTML only - turn every other output format off
                        sed -i 's|^GENERATE_HTML[ \\t]*=.*|GENERATE_HTML = YES|'     ${DOXYFILE}
                        sed -i 's|^GENERATE_LATEX[ \\t]*=.*|GENERATE_LATEX = NO|'    ${DOXYFILE}
                        sed -i 's|^GENERATE_RTF[ \\t]*=.*|GENERATE_RTF = NO|'        ${DOXYFILE}
                        sed -i 's|^GENERATE_XML[ \\t]*=.*|GENERATE_XML = NO|'        ${DOXYFILE}
                        sed -i 's|^GENERATE_MAN[ \\t]*=.*|GENERATE_MAN = NO|'        ${DOXYFILE}
                        sed -i 's|^GENERATE_DOCBOOK[ \\t]*=.*|GENERATE_DOCBOOK = NO|' ${DOXYFILE}
                    '''
                }
            }
        }

        stage('Run doxygen') {
            steps {
                dir("${REPO_DIR}") {
                    sh 'doxygen ${DOXYFILE}'
                }
            }
        }

        stage('Package & archive') {
            steps {
                // doxygen drops HTML under <repo>/html by default
                sh 'tar -czf doc.tar.gz -C "${REPO_DIR}" html'
                archiveArtifacts artifacts: 'doc.tar.gz', fingerprint: true
            }
        }
    }
}
