## Start

- Follow [guide1](https://docs.usertour.io/open-source/self-hosting), [guide2](https://docs.usertour.io/open-source/usertourjs)

- Not supports arm64 because PRISMA_BINARY_PLATFORM=linux-musl-openssl-3.0.x doesn't have arm version

```sh
cp ../.env.example .env
docker compose up -d
open localhost:8011
login with lisa@simpson.com:secret42

Create Flow
	Auto-start flow: true
	Once per user
	Step
		tooltip:
			CSS selector: demo site eleemnt
			text
			add button - add action - go to step 2


Test it
	edit index.html
    const API_URL = 'http://localhost:8011'
    const TOKEN = ''
    const USER_ID = '6'  # increase this for testing because once per user.
	serve .
	open localhost:3300
```
