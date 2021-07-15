To use the `k-*` [Kafka Helper Scripts](../tree/main/bin):
1. Run this command to copy the latest `__k-functions` and `k-*` scripts to your `~/bin` folder.
   ```bash
   mkdir -p "${HOME}/bin/"; \
   for SCRIPT in __k-functions k-avro-console-consumer k-avro-console-producer k-console-consumer k-console-producer k-consumer-groups k-copy-schema k-topics; do \
     rm -f "${HOME}/bin/${SCRIPT}"; \
     wget "https://raw.githubusercontent.com/theryanwatson/confluent-kafka-helpers/main/bin/${SCRIPT}" -P "${HOME}/bin/"; \
     chmod +x "${HOME}/bin/${SCRIPT}"; \
   done;
   ```
1. If not already added, add your home bin path to your `~/.profile` (and restart or source the file, as needed)
   ```bash
   # set PATH so it includes user's private bin if it exists
   if [ -d "${HOME}/bin" ] ; then
       PATH="${HOME}/bin:$PATH"
   fi
   ```
1. Setup your [Local Confluent Platform](Setup-Local-Confluent-Platform), including adding the `${CONFLUENT_HOME}` environment variable and Confluent Bin to your `~/.profile`.
1. Create `~/.ccloud/{{ env-prefix }}.config` files for each environment you wish to use, according to the Confluent CLI Tools Config. e.g. `qa.config`, `qa2.config`, `prod.config`, etc. For example:
   ```properties
   ssl.endpoint.identification.algorithm=https
   security.protocol=SASL_SSL
   sasl.mechanism=PLAIN
   request.timeout.ms=20000
   retry.backoff.ms=500
   sasl.jaas.config=org.apache.kafka.common.security.plain.PlainLoginModule required username\="{{ username }}" password\="{{ password }}";
   bootstrap.servers={{ host }}.us-east-1.aws.confluent.cloud\:9092
   #schema.registry=http://{{ path }}
   ```
   * NOTE the addition of the commented out `schema.registry=` URL. This is used by the [k-avro-console-consumer](../tree/main/bin/k-avro-console-consumer) and [k-avro-console-producer](../tree/main/bin/k-avro-console-producer) wrappers.
