You'll need this bash script:

```bash
#! /usr/bin/env bash

TOKEN="CI_GS1wVyzxjWmbZsg9kFw"
JOB_ID=$1

echo $JOB_ID
echo $TOKEN

curl -s -X POST \
-H "Content-Type: application/json" \
-H "Accept: application/json" \
-H "Travis-API-Version: 3" \
-H "Authorization: token $TOKEN" \
-d '{ "quiet": true }' \
https://api.travis-ci.org/job/$JOB_ID/debug
```

Run it like this:
`bash travis-debug.sh <job_id>`

Follow the directions [here](https://docs.travis-ci.com/user/running-build-in-debug-mode/)