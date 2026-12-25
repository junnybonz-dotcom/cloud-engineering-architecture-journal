
---

## November 1-21 - TOO BUSY SLEEPING BECAUSE ITS MY SEMESTER BREAK

## November 22 — Portfolio Engineering Milestone

### Project Improvements

- Separated the Boto3 AWS Inventory Report into its own repository.
- Improved shared AWS region configuration and pagination.
- Added mocked unit tests for AWS inventory operations.
- Improved the Weather Logger API validation and SQLite handling.
- Added automated tests to the Weather Logger.
- Upgraded the Log Scanner with argparse, regex search, and file-size formatting.
- Upgraded the API Logger with configurable repositories, UTC timestamps, response validation, and JSONL output.

### Engineering Practices

- Added automated unit tests using mocks and temporary files or databases.
- Added GitHub Actions workflows to the four standalone repositories.
- Configured CI to test Python 3.12, 3.13, and 3.14.
- Practiced using feature branches, commits, pull requests, and merges.
- Improved project documentation and repository organization.

### What I Learned

- Why automated tests should not depend on live APIs or cloud resources.
- How mocking helps isolate application behavior.
- How CI can validate code across multiple Python versions.
- Why generated files, caches, and local runtime data should stay out of Git.
- Why project documentation must reflect the actual implementation.

### Next Improvements

- Continue strengthening Linux, Python, SQL, and networking fundamentals.
- Practice reproducing project logic independently.
- Keep project documentation and weekly learning records current.

## December 22, 2026 (Create An Volume Docker Name)

- What I did: Made the SQLite database path configurable using DB_PATH and created the wl-data named volume.
- What broke: Database is unable to use the file is it because the /data directory is an root ownership and I change that to my /app directory to 1000 and the /data directory to 1000 because now the /data is writable to the app user and group
- What's next: Run Weather Logger twice and prove the database survives container removal.

## December 23, 2026 (Proving Persistance Proof)

- What I did:
 1. Is to test the volume persistent is legit by testing 3 different containers and also inspect an database record

- How I did it:
 1. First is I run the first container using: `sudo docker run --rm -v wl-data:/data -e DB_PATH=/data/weather.db weather-logger` and It does as expected It displays the codes output and automatically removed the container when exit but the volume data remains.
 
 2. Second is to run AGAIN the same command using: `sudo docker run --rm -v wl-data:/data -e DB_PATH=/data/weather.db weather-logger` and again It display usually but this time the second container can read the existing records and the previous record still remains

 3. Third is an seperate python container I use this because I wanted to inspect the database records by using this command: `sudo docker run --rm -v wl-data:/data python:3.12-slim python -c "import sqlite3; print(sqlite3.connect('/data/weather.db').execute('SELECT COUNT(*) FROM weather_log).fetchone())` now what this do is to use the python image and display on how many records is on the database from the table weather_log and still uses the same Weather Logger database volume.

- What Broke:
 1. Nothing I Expect something would break and do a whole troubleshooting again but its all goods.

- What I learn:
 1. Volume persistance work YAY!  