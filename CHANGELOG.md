# Changelog


## 2023-03-02
- Handle the case when the external service returns an empty list

## 2023-03-02
- Correct the formula used for calculating the backoff delay

## 2023-03-08
- Refactor exports so the public API is clearer and easier to use

## 2023-03-08
- Add proper error handling for invalid config so the app doesn't crash on startup

## 2023-03-23
- Adjust the batch size to reduce memory usage on large inputs

## 2023-03-26
- Fix race condition in the cache that could return stale data under load

## 2023-03-29
- Improve the startup time by lazy-loading the heavy modules

## 2023-04-07
- Refactor the client to use async context manager for the session

## 2023-04-07
- Remove deprecated CLI flag and update docs to use the new option

## 2023-04-10
- Simplify the config merge logic so overrides are predictable

## 2023-04-10
- Clean up the test fixtures and move shared data to a single file

## 2023-04-16
- Support passing options through the config file as well as CLI

## 2023-04-19
- Adjust the threshold so we only log when it's actually an issue

## 2023-04-19
- Improve the CLI help text so it's clear how to use each option

## 2023-04-25
- Clean up duplicate logic between the sync and async code paths

## 2023-04-25
- Improve the CLI help text so it's clear how to use each option

## 2023-04-28
- Update the example config with all available options and comments

## 2023-04-28
- Fix the memory leak in the long-running worker process

## 2023-04-28
- Improve the error recovery when the database connection is lost

## 2023-05-01
- Implement a small in-memory cache for the config to avoid re-reading

## 2023-05-04
- Simplify the validation flow by reusing the same schema

## 2023-05-04
- Handle the partial write case and retry the remaining bytes

## 2023-05-10
- Clean up duplicate logic between the sync and async code paths

## 2023-05-22
- Improve performance by caching the result of the expensive lookup

## 2023-05-25
- Refactor the data layer to separate read and write paths

## 2023-05-31
- Support both YAML and JSON config formats for flexibility

## 2023-06-06
- Implement retry logic for the API client when the remote returns 5xx

## 2023-06-09
- Correct the formula used for calculating the backoff delay

## 2023-06-09
- Clean up the deprecated alias and point callers to the new name

## 2023-06-30
- Correct the docstring to match the actual behavior of the function

## 2023-07-06
- Update the deployment docs with the new environment variables

## 2023-08-02
- Update the API docs with the new query parameters and examples

## 2023-08-05
- Fix issue where empty input was not validated before passing to the parser

## 2023-08-23
- Clean up debug print statements before the release

## 2023-08-23
- Fix race condition in the cache that could return stale data under load

## 2023-08-26
- Fix the test that was flaky due to reliance on system time

## 2023-09-04
- Update README with installation steps and environment variable documentation

## 2023-09-07
- Adjust the threshold so we only log when it's actually an issue

## 2023-09-13
- Refactor the parser to use a proper state machine instead of regex

## 2023-09-13
- Handle missing optional field in the response without raising

## 2023-09-13
- Add a small delay between retries to avoid thundering herd

## 2023-09-19
- Adjust timeout and retry settings based on production observations

## 2023-09-22
- Clean up the test fixtures and move shared data to a single file

## 2023-09-25
- Correct the default path used when no config file is specified

## 2023-09-28
- Remove hardcoded credentials and move to env-based configuration

## 2023-10-10
- Handle the partial write case and retry the remaining bytes

## 2023-10-16
- Support custom headers in the client for API key or auth tokens

## 2023-10-19
- Adjust log level for noisy messages that were filling the logs

## 2023-10-31
- Handle the case when the external service returns an empty list

## 2023-10-31
- Add proper error handling for invalid config so the app doesn't crash on startup

## 2023-10-31
- Implement retry logic for the API client when the remote returns 5xx

## 2023-11-06
- Support environment-specific overrides via separate config files

## 2023-11-06
- Remove the unused parameter that was left from an old refactor

## 2023-11-24
- Support environment-specific overrides via separate config files

## 2023-12-12
- Support loading config from multiple files with later overriding earlier

## 2023-12-18
- Update README with installation steps and environment variable documentation

## 2023-12-18
- Improve the default config so it works out of the box for dev

## 2023-12-18
- Remove hardcoded credentials and move to env-based configuration

## 2023-12-18
- Simplify the build script by using the same steps for dev and prod

## 2024-01-02
- Handle the case when the config file exists but is not readable

## 2024-01-11
- Refactor the helper to accept an optional callback for progress

## 2024-01-11
- Fix bug where the parser would hang on malformed input

## 2024-01-17
- Correct the docstring to match the actual behavior of the function

## 2024-01-17
- Handle missing optional field in the response without raising

## 2024-01-29
- Clean up debug print statements before the release

## 2024-01-29
- Remove obsolete workaround now that the upstream bug is fixed

## 2024-02-01
- Implement proper cleanup of resources when the process receives SIGTERM

## 2024-02-13
- Refactor utils to use a single source of truth for default values

## 2024-02-16
- Fix the test that was flaky due to reliance on system time

## 2024-02-22
- Add proper error handling for invalid config so the app doesn't crash on startup

## 2024-02-22
- Fix the test that was flaky due to reliance on system time

## 2024-02-28
- Fix the memory leak in the long-running worker process

## 2024-03-11
- Bump the Docker base image to get the latest security patches

## 2024-03-11
- Handle connection reset by the peer without crashing the worker

## 2024-03-14
- Clean up the formatting and run the linter on the changed files

## 2024-03-14
- Clean up the deprecated alias and point callers to the new name

## 2024-03-14
- Fix issue where empty input was not validated before passing to the parser

## 2024-04-01
- Correct the formula used for calculating the backoff delay

## 2024-04-07
- Correct the default value for the feature flag in production

## 2024-04-16
- Clean up leftover code from the previous implementation

## 2024-04-22
- Fix the encoding issue when reading config files with non-ASCII

## 2024-04-22
- Implement retry logic for the API client when the remote returns 5xx

## 2024-04-25
- Clean up duplicate logic between the sync and async code paths

## 2024-04-25
- Support config reload without restart via SIGHUP or file watch

## 2024-05-07
- Add proper error handling for invalid config so the app doesn't crash on startup

## 2024-05-22
- Handle the case when the config file exists but is not readable

## 2024-05-28
- Simplify the validation flow by reusing the same schema

## 2024-06-12
- Adjust the batch size to reduce memory usage on large inputs

## 2024-06-12
- Refactor utils to use a single source of truth for default values
