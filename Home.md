# Monresql: MongoDB to PostgreSQL Data Pipeline Tool

## Overview

Monresql is a specialized library designed to facilitate efficient data replication, transfer, and synchronization from MongoDB to PostgreSQL databases. Inspired by similar tools like Moresql, Monresql focuses on unidirectional data movement, ensuring seamless integration and synchronization between MongoDB documents and PostgreSQL tables.

## Key Features

- **Data Replication**: Efficiently replicate data from MongoDB collections to corresponding PostgreSQL tables.
  
- **Incremental Updates**: Support for incremental updates to keep PostgreSQL data up-to-date without full data reloads.
  
- **Performance Optimization**: Optimizes data transfer processes for minimal latency and optimal resource utilization.

## API Reference

### `loadMapFile()`

Loads a mapping file to define how MongoDB documents should be mapped to PostgreSQL tables.

### `validatePostgresTable()`

Validates the existence of a PostgreSQL table to ensure it's ready for data replication.

### `replicate()`

Initiates the data replication process from MongoDB to PostgreSQL based on the loaded mapping.

### `sync()`

Starts the synchronization process, ensuring that changes in MongoDB are reflected in PostgreSQL in real-time and also save the marker to sync from the last stopped mark if the service stopped

## Getting Started

### Installation

To install Monresql, follow these steps:
if you like to add or edit the core logics of the codes
1. Clone the repository: 
   ```bash   git clone https://github.com/Havenganesh/monresql.git

2. get as go library :
   ```bash   go get github.com/Havenganesh/monresql

To install Monresql, follow these steps:

1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/monresql.git