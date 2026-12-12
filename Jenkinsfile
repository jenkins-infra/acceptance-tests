#!/usr/bin/env groovy

/*
 * Making sure that we can follow the steps necessary to install the latest
 * MSI for Windows.
 */

properties([
    buildDiscarder(logRotator(numToKeepStr: '15')),
    // Do not resume build after controller restart
    disableResume(),
    durabilityHint('PERFORMANCE_OPTIMIZED'),
    // Only one build running at a time, stop prior build if new build starts
    disableConcurrentBuilds(abortPrevious: true),
    pipelineTriggers([cron('H H/8 * * *')]), // Run once every 8 hours (three times a day)
])

node('maven-25-windows') {
    timestamps {
        stage('Install the MSI file') {
            checkout scm
            bat 'install-msi.bat'
        }
    }
}
