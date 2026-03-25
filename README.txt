OSM Tile Server Deployment
==========================

Self-hosted OpenStreetMap tile server using the bernd-roth/openstreetmap-tile-server
Docker image. Serves map tiles at /tile/{z}/{x}/{y}.png with hourly incremental updates
from the OpenStreetMap replication server.


Prerequisites
-------------

- Docker and Docker Compose
- At least 100 GB free disk space for the planet PBF file
- At least 1 TB free disk space for the PostgreSQL database after import
- Recommended: 16+ GB RAM, 4+ CPU cores
- A fast SSD is strongly recommended for the database volume


Step 1: Clone this repository
------------------------------

    git clone https://github.com/bernd-roth/osm-tile-deployment.git
    cd osm-tile-deployment


Step 2: Create the Docker volume
---------------------------------

The database is stored in a named Docker volume called "osm-data". Create it before
the first run:

    docker volume create osm-data


Step 3: Download the planet PBF file
--------------------------------------

Download the full OpenStreetMap planet file (~86 GB). This will take several hours
depending on your internet connection.

    wget https://planet.openstreetmap.org/pbf/planet-latest.osm.pbf

Alternatively, if you only need a specific region (e.g., Europe, a single country),
download a regional extract from https://download.geofabrik.de/ instead. This will
be much smaller and faster to import.

    # Example: Austria
    wget https://download.geofabrik.de/europe/austria-latest.osm.pbf -O planet-latest.osm.pbf


Step 4: Import the data into the database
-------------------------------------------

This imports the PBF file into PostgreSQL with osm2pgsql and initializes the
replication system for incremental updates. This step takes a long time:

- Full planet: roughly 12-48 hours depending on hardware
- Regional extract: minutes to a few hours depending on size

    docker run --rm \
      -v osm-data:/data/database/ \
      -v $(pwd)/planet-latest.osm.pbf:/data/region.osm.pbf \
      -e THREADS=8 \
      -e UPDATES=enabled \
      bernd-roth/openstreetmap-tile-server:latest \
      import

Adjust THREADS to match the number of CPU cores you want to use for the import.

IMPORTANT: The -e UPDATES=enabled flag during import is required. It initializes the
replication state so that incremental updates work when the server is running.


Step 5: Start the tile server
------------------------------

    docker compose up -d

The tile server will be available at:

    http://localhost:5555/tile/{z}/{x}/{y}.png

For example, to view a tile at zoom level 2:

    http://localhost:5555/tile/2/2/1.png


Step 6: Verify incremental updates are working
------------------------------------------------

The server automatically applies hourly diffs from the OpenStreetMap replication
server. Check the update status with:

    docker exec osm-tile-server sudo -u renderer osm2pgsql-replication status -d gis

Check the update logs with:

    docker exec osm-tile-server tail -20 /var/log/tiles/run.log

A healthy log looks like this:

    [2026-03-25 20:17:01] 7230 start import from seq-nr 118383, replag is 857821s
    [2026-03-25 20:17:01] 7230 downloading diff
    [2026-03-25 20:17:04] 7230 filtering diff skipped
    [2026-03-25 20:17:04] 7230 importing diff
    [2026-03-25 20:21:05] 7230 expiring tiles
    [2026-03-25 20:21:05] 7230 Done with import

Each hourly diff takes approximately 2-5 minutes to apply for a full planet database.


Stopping and restarting
------------------------

    docker compose down       # stop the server
    docker compose up -d      # start it again

Stopping the server is safe at any time, including during an update. On restart,
updates resume from the last successfully applied sequence number. No data is lost.

The database is stored in the osm-data Docker volume and persists across container
restarts and removals.

WARNING: Do NOT delete the osm-data volume unless you want to start over with a
fresh import. Deleting it means re-importing the entire planet file.


Changing the port
------------------

Edit docker-compose.yml and change the port mapping:

    ports:
      - "8080:80"    # change 5555 to your desired port


Configuration reference
------------------------

Environment variables in docker-compose.yml:

    THREADS          Number of threads for tile rendering (default: 4)
    UPDATES          Set to "enabled" to activate hourly incremental updates
    REPLICATION_URL  Replication server URL (default: https://planet.openstreetmap.org/replication/hour/)


Docker image
-------------

This deployment uses the bernd-roth/openstreetmap-tile-server image.
Source: https://github.com/bernd-roth/openstreetmap-tile-server
