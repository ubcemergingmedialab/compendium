pipeline {
    agent { label 'linux' }
    tools {
        // Same major version as the GitHub Pages workflow
        nodejs '20'
    }

    options {
        // Keep the build records, with their console logs, for the last 5 builds,
        // and archived files only for the most recent one.
        buildDiscarder(logRotator(numToKeepStr: '5', artifactNumToKeepStr: '1'))
    }

    stages {
        stage("Checkout"){
            steps {
                checkout scm
            }
        }
        stage("Install dependencies"){
            steps {
                // The app lives in the eml-compendium folder
                dir('eml-compendium') {
                    sh 'npm ci'
                }
            }
        }
        stage("Build"){
            steps {
                dir('eml-compendium') {
                    sh 'npm run build'
                }
            }
        }
        stage("Archive"){
            steps {
                // Fingerprinting allows us to find where a build came from (ie archive files -> version)
                // allowEmptyArchive: false fails the build if no files match
                archiveArtifacts artifacts: 'eml-compendium/dist/**/*',
                                 fingerprint: true,
                                 allowEmptyArchive: false
            }
        }
    }
    post {
        cleanup {
            // Delete the whole workspace after every build, node_modules included, so the
            // agents don't run out of disk. cleanWs leaves the @tmp and @script folders next to
            // the workspace, so those are removed too. A cleanup problem never fails the build.
            catchError(buildResult: 'SUCCESS', stageResult: 'SUCCESS') {
                cleanWs(deleteDirs: true, notFailBuild: true)
                dir("${env.WORKSPACE}@tmp") { deleteDir() }
                dir("${env.WORKSPACE}@script") { deleteDir() }
            }
        }
    }
}
