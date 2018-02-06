See https://github.com/scribam/rpcs3/wiki for more NIDs to bruteforce.

    ./hashcat --hash-type 88888 \
              --attack-mode 3 \
              --keep-guessing \
              --outfile outfile.txt \
              --potfile-disable \
              --opencl-device-types 1 \
              --optimized-kernel-enable \
              --increment \
              -1 ?l?u?d_ \
              ad8d9839 \
              cellRtcAlarm?1?1?1?1?1?1?1?1?1?1?1?1
