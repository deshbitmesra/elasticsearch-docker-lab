# Elasticsearch Docker Learning Project

This project provides a Docker-based setup for running Elasticsearch and Kibana. It is designed to help you learn how to deploy and manage these services using Docker.

## Project Structure

- `docker-compose.yml`: Defines the services, networks, and volumes for the Elasticsearch and Kibana containers.
- `.gitignore`: Specifies files and directories to be ignored by Git, such as logs and data directories.
- `config/`: Contains configuration files for Elasticsearch and Kibana.
  - `elasticsearch/README.md`: Configuration details specific to the Elasticsearch service.
  - `kibana/README.md`: Configuration details specific to the Kibana service.
- `data/`: Contains data storage for Elasticsearch and Kibana.
  - `elasticsearch/README.md`: Describes the data storage for Elasticsearch.
  - `kibana/README.md`: Describes the data storage for Kibana.
- `logs/`: Contains logging information for Elasticsearch and Kibana.
  - `elasticsearch/README.md`: Describes the logging for Elasticsearch.
  - `kibana/README.md`: Describes the logging for Kibana.

## Getting Started

1. **Clone the repository**:
   ```bash
   git clone <repository-url>
   cd elasticsearch-docker-learning
   ```

2. **Start the services**:
   ```bash
   docker-compose up
   ```

3. **Access Kibana**:
   Open your browser and navigate to `http://localhost:5601` to access the Kibana interface.

4. **Access Elasticsearch**:
   You can access Elasticsearch directly at `http://localhost:9200`.

## Additional Information

For more detailed configuration options and usage instructions, please refer to the respective `README.md` files in the `config`, `data`, and `logs` directories.