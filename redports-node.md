# Setup

## poudriere

    poudriere jail -c -j 102amd64 -v 10.2-RELEASE -a amd64
    poudriere ports -c -p 102amd64

## redports-node

    redports-node -s
    redports-node -s 102amd64=10.1-RELEASE-amd64
