FROM registry.access.redhat.com/ubi9-minimal@sha256:d529488be6796da23a6957df54c1ba7319372de0b1e35f941626998ccdbcfa2b as app

RUN microdnf -y module enable nodejs:18 && microdnf install -y nodejs
RUN microdnf -y install python3
RUN microdnf -y install make gcc g++
RUN npm install -g @bitwarden/cli
RUN microdnf -y remove make gcc g++ && microdnf clean all