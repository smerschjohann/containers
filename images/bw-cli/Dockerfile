FROM registry.access.redhat.com/ubi9-minimal@sha256:1d62b1883cb801db5602de69e125bc565651709dd454556f13a722b731445820 as app

RUN microdnf -y module enable nodejs:18 && microdnf install -y nodejs
RUN microdnf -y install python3
RUN microdnf -y install make gcc g++
RUN npm install -g @bitwarden/cli
RUN microdnf -y remove make gcc g++ && microdnf clean all