FROM docker.elastic.co/elasticsearch/elasticsearch:8.15.0

# Configure single-node mode
ENV discovery.type=single-node
ENV ES_JAVA_OPTS="-Xms512m -Xmx512m"

# Expose Elasticsearch ports
EXPOSE 9200 9300
