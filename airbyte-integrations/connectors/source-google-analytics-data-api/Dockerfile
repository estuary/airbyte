ARG AIRBYTE_TO_FLOW_TAG="dev"
FROM ghcr.io/estuary/airbyte-to-flow:$AIRBYTE_TO_FLOW_TAG as airbyte-to-flow

FROM airbyte/source-google-analytics-data-api:1.0.0@sha256:823fad926ee9a6a53b58cbea9d2918a872b5cc9061df4d4881bc5d3ccc6835a6

COPY --from=airbyte-to-flow /airbyte-to-flow ./
ENTRYPOINT ["/airbyte/integration_code/airbyte-to-flow", "--connector-entrypoint", "python /airbyte/integration_code/main.py"]

COPY spec.patch.json ./
COPY documentation_url.patch.json ./
COPY oauth2.patch.json ./
COPY streams/* ./streams/

LABEL io.airbyte.version=v3
LABEL io.airbyte.name=airbyte/source-google-analytics-data-api
LABEL FLOW_RUNTIME_PROTOCOL=capture
LABEL CONNECTOR_PROTOCOL=flow-capture
LABEL FLOW_RUNTIME_CODEC=json
LABEL dev.estuary.usage-rate=0.0
