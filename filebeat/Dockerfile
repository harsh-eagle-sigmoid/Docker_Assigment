filebeat.inputs:
  - type: log
    enabled: true
    paths:
      - /var/log/nginx/*.log
    tags: ["nginx"]

setup.kibana:
  host: "http://kibana:5601"
  username: "elastic"
  password: "${ELASTIC_PASSWORD}"

output.elasticsearch:
  hosts: ["http://elasticsearch:9200"]
  username: "beats_system"
  password: "${BEATS_SYSTEM_PASSWORD}"

setup.template.enabled: true
setup.template.name: "filebeat"
setup.template.pattern: "filebeat-*"

processors:
  - add_host_metadata: ~
  - add_cloud_metadata: ~
