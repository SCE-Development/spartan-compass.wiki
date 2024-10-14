## Setup

### Cloning the Repository

Install [git](https://git-scm.com/downloads) and clone the repo:

```sh
git clone https://github.com/SCE-Development/spartan-compass/
```

### Installing bun

- I recommend using [bun](https://bun.sh/) for faster installations and efficient disk space usage compared to npm.

- Install bun with this command:

```sh
curl -fsSL https://bun.sh/install | bash
```

### Running the Database

1. Install Docker:

- For Windows: [here](https://docs.docker.com/desktop/windows/install/)
- For Mac: [here](https://docs.docker.com/desktop/mac/install/)
- For Linux: [here](https://docs.docker.com/desktop/linux/install/)

2. Start the local databases with:

```sh
bun run db:start
```

### Setting up Environment Variables

To connect to the local database instance, you need to create a `.env` file with the appropriate `DATABASE_URL`.

1. Copy the `.env.example` file:

```sh
cp .env.example .env
```

2. Open the `.env` file and update the `DATABASE_URL` value to point to your local database instance:

```
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/postgres
```

> [!WARNING]
> Only do the third step after the [Tutorial - Implementing a Complete Feature](https://github.com/SCE-Development/spartan-compass/wiki/Tutorial-%E2%80%90-Implementing-a-complete-feature)

3. Generate and run our database migrations on our local db and optionally seed it for sample data:

```sh
bun run db:generate
bun run db:migrate
bun run db:seed
```

## Running the Application

To start the application, you first need to install the dependencies with:

```sh
bun install
```

Then, start the application with:

```sh
bun dev
```

Congrats! If you reached this step, everything should be working. If you had any issues, feel free to post them in the dev team channel.

At this point, you should move on to [Tutorial - Implementing a Complete Feature](https://github.com/SCE-Development/spartan-compass/wiki/Tutorial-%E2%80%90-Implementing-a-complete-feature).
