# Incidents seed 17. last 4 digits (0386)

## Fault 1: status_code returns 500 instead of 503
Symptom: test_status_code and test_summary_with_devices_down failed with `assert 500 == 503`.
Cause: status_code returned 500 when a device was down, but it should be 503 (service unavailable).
Fix: changed `return 500` to `return 503` in linkwatch.py.
Prevent: run pytest in CI and don't merge when a test fails.

## Fault 2: server only listens on 127.0.0.1
Symptom: test_listens_on_every_interface failed because HOST was '127.0.0.1'.
Cause: 127.0.0.1 is loopback, so nothing outside the container can reach port 8817.
Fix: changed HOST to "0.0.0.0" in server.py.
Prevent: always bind to 0.0.0.0 for services in containers.

## Fault 3: /health answers "up" instead of "ok"
Symptom: test_health failed with `{'status': 'up'} != {'status': 'ok'}`.
Cause: handle() sent "up", but the README and tests expect "ok".
Fix: changed "up" to "ok" in the /health line in server.py.
Prevent: keep a test for the exact health check response.

## Fault 4: CI uses matrix.python, which doesn't exist
Symptom: the Install Python step got an empty version, so the jobs didn't use 3.10 and 3.12.
Cause: the matrix key is python-version but the step reads matrix.python.
Fix: changed it to `${{ matrix.python-version }}` in ci.yml.
Prevent: lint the workflow with actionlint.

## Fault 5: Jenkinsfile has agent none
Symptom: the sh steps would fail with "Required context class hudson.FilePath is missing".
Cause: agent none gives the pipeline no node, and no stage sets its own agent.
Fix: changed `agent none` to `agent any` in the Jenkinsfile.
Prevent: run the Jenkinsfile through the pipeline linter before pushing.

## Fault 6: Dockerfile doesn't copy the data folder
Symptom: requests to the container fail with FileNotFoundError for /app/data/links.log.
Cause: the Dockerfile only copies the .py files, so links.log isn't in the image.
Fix: added `COPY data/ ./data/` to the Dockerfile.
Prevent: run the container in CI and curl /summary.

## Fault 7: compose build context is ./app
Symptom: `docker compose build` fails because ./app isn't found.
Cause: there's no app folder, the Dockerfile is in the project root.
Fix: changed `context: ./app` to `context: .` in compose.yaml.
Prevent: run `docker compose build` in CI.

## Fault 8: cache_valid_time is "one hour"
Symptom: the apt task fails because cache_valid_time can't be converted to an int.
Cause: cache_valid_time needs a number of seconds, not text.
Fix: changed it to 3600 in ansible/site.yml.
Prevent: run ansible-lint before deploying.