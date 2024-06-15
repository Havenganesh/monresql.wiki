# Monresql: MongoDB to PostgreSQL Data Pipeline Tool

## Overview

Monresql is a specialized library designed to facilitate efficient data replication, transfer, and synchronization from MongoDB to PostgreSQL databases. Inspired by similar tools like Moresql, Monresql focuses on unidirectional data movement, ensuring seamless integration and synchronization between MongoDB documents and PostgreSQL tables.

## Key Features

- **Data Replication**: Efficiently replicate data from MongoDB collections to corresponding PostgreSQL tables.
  
- **Incremental Updates**: Support for incremental updates to keep PostgreSQL data up-to-date without full data reloads.
  
- **Performance Optimization**: Optimizes data transfer processes for minimal latency and optimal resource utilization.

## API Reference

### `LoadFieldsMap()`

Loads a mapping file to define how MongoDB documents should be mapped to PostgreSQL tables.

### `ValidateOrCreatePostgresTable()`

Validates the existence of a PostgreSQL table to ensure it's ready for data replication.

### `Replicate()`

Initiates the data replication process from MongoDB to PostgreSQL based on the loaded mapping.

### `Sync()`

Starts the synchronization process, ensuring that changes in MongoDB are reflected in PostgreSQL in real-time and also save the marker to sync from the last stopped mark if the service stopped

### `NewSyncOptions()`

NewSyncOptions will return the pointer of the syncoptions struct with default values of 

&syncOptions{checkpoint: true, checkPointPeriod: time.Minute * 1, lastEpoch: 0, reportPeriod: time.Minute * 1}
then you can edit and change the values by set methods

## Getting Started

### Installation

To install Monresql, follow these steps:
if you like to add or edit the core logics of the codes
1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/monresql.git

2. get as go library :
   ```bash
   go get github.com/Havenganesh/monresql
