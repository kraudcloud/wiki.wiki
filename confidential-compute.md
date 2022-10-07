container are launched with memory encryption by default. 

If you need amd-snp attestation, launch with --label "kraud.cloud/snp=1"  which makes /dev/sev-guest available, but disables access to gfs volumes.