FROM registry.access.redhat.com/ubi9/ubi-minimal:9.9-1797315903@sha256:1d62b1883cb801db5602de69e125bc565651709dd454556f13a722b731445820 as skill

RUN microdnf install -y python3 pip

COPY . /src

WORKDIR /src
RUN pip install -r requirements.txt

CMD python3 lambda_function.py