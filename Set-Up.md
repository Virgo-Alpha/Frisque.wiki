# Development Environment Set up

This guide provides the complete steps to set up the Frisque development environment on your local machine. The project is fully containerized using [Docker](https://docs.docker.com/engine/install/) to ensure consistency across all developers.

## Prerequisites

You must have the following software installed on your system:

  * [Docker](https://docs.docker.com/engine/install/)
  * [[Docker Compose](https://docs.docker.com/compose/install/)](https://docs.docker.com/compose/install/)

## Step 1: Set Up the Main Django Application

This will get the core web application, database, and background worker services running.

1.  **Clone the Repository:**

    ```bash
    git clone https://github.com/your-username/frisque.git
    cd frisque
    ```

2.  **Configure Environment Variables:**
    The Django application requires a `.env` file for configuration. We provide a template for this.

      * Copy the example file to create your local environment file:
        ```bash
        cp .env.example .env
        ```
      * Open the `.env` file and fill in any necessary values (for local development, the defaults are usually sufficient).

3.  **Build and Run the Containers:**
    This single command will build the Docker images and start all the services defined in `docker-compose.yml` (web, db, celery).

    ```bash
    docker-compose up --build
    ```

    The first time you run this, it will take several minutes to download and build the images. Subsequent runs will be much faster. You should see logs from all the services in your terminal.

4.  **Apply Database Migrations:**
    Open a **new terminal window**, navigate to the project root, and run the migrate command. This sets up the database schema.

    ```bash
    docker-compose exec web python manage.py migrate
    ```

## Step 2: Set Up the AI Agent Services

The AI agents run as separate microservices. You will need to set up each agent you are working on. Here, we'll use the `websearchagent` as an example.

1.  **Navigate to the Agent's Directory:**

    ```bash
    cd agents/websearchagent/
    ```

2.  **Configure Agent Environment Variables:**
    Each agent has its own `.env` file for its specific API keys.

      * Copy the example file:
        ```bash
        cp .env.example .env
        ```
      * Open the new `.env` file and add your `TAVILY_API_KEY`.

3.  **Install Agent Dependencies:**
    Run the `make install` command. This uses `uv` to create a local virtual environment for the agent and installs the dependencies listed in its `pyproject.toml`.

    ```bash
    make install
    ```

You are now fully set up to run the application and tests.

-----
