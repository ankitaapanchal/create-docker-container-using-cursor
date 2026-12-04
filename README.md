<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# Create a Docker Container using Cursor

**Project Link:** [View Project](https://nextwork.ai/projects/4b773c49-8a82-5db1-8464-78eaa8077b10)

**Author:** Ankita Panchal

---

## Introducing Today's Project!

In this project, I'm going to create a Docker container using Docker MCP and Cursor.

### Key tools and concepts

The key tools I used include Cursor, Docker Desktop, and MCP. One of the key concepts I learned is how MCP enables Cursor to interact with other applications.

### Challenges and wins

This project took me approximately 50 minutes to complete. The most challenging parts were installing and configuring the correct versions of the tools and understanding how to write effective prompts for future projects.

### Why I did this project

I completed this project today to learn how to create Docker containers using Cursor. Another MCP skill I would like to learn is how to fine-tune agents.

## Setting Up Cursor and Docker Desktop

In this step, I'm installing Cursor and Docker Desktop. I need Cursor because it is an AI-powered code editor that will allow me to control Docker. Docker Desktop will help me run containers on my laptop.

![Setting Up Cursor and Docker Desktop](https://nextwork.ai/elated_pink_wise_bird/uploads/4b773c49-8a82-5db1-8464-78eaa8077b10_8h9i0j1k)

### Why Docker containers?

Docker containers are useful because they allow applications to run in isolated environments without requiring their dependencies to be installed directly on the host system. They also help prevent applications from interfering with the local system.

## Connecting Cursor to Docker with MCP

In this step, I'm enabling the Docker MCP which allows Cursor to create and manage Docker containers and control infrastructure using natural language.

![Connecting Cursor to Docker with MCP](https://nextwork.ai/elated_pink_wise_bird/uploads/4b773c49-8a82-5db1-8464-78eaa8077b10_8g9h0i1j)

### Installing Python and uv

To set up the Docker MCP, I installed Python and uv because Python is widely used in AI and data engineering, and Docker MCP is built using Python. uv is 10–100 times faster than traditional Python package management tools.

### What the Docker MCP can do

The Docker MCP lets me connect AI assistants to Docker environments and manage containerized applications using natural-language instructions.

The actions I can perform using Docker MCP include managing containers, managing images, viewing logs, troubleshooting errors, inspecting configurations, working with Docker Compose, monitoring container status, and assisting with application deployment.

## Creating My First PostgreSQL Container

In this step, I'm going to use Docker MCP to create a PostgreSQL container by prompting Cursor AI. Then, I'll verify whether the container was created successfully.

![Creating My First PostgreSQL Container](https://nextwork.ai/elated_pink_wise_bird/uploads/4b773c49-8a82-5db1-8464-78eaa8077b10_7k8m9n0p)

### Verifying the container

I verified that my container was running by checking Docker Desktop. I could see that my container, my-db, was running, along with its container ID, image name, and port number.

![Creating My First PostgreSQL Container](https://nextwork.ai/elated_pink_wise_bird/uploads/4b773c49-8a82-5db1-8464-78eaa8077b10_2q3r4s5t)

## Orchestrating Multiple Containers with Docker Compose

In this step, I'm setting up two containers: PostgreSQL and Adminer. Docker Compose will help me create and run both containers at the same time.

### Setting up the docker-compose.yml file

I created a docker-compose.yml file that defines two containers: PostgreSQL and Adminer. PostgreSQL is the database, and Adminer provides a web-based UI that allows me to view and manage my database.

![Orchestrating Multiple Containers with Docker Compose](https://nextwork.ai/elated_pink_wise_bird/uploads/4b773c49-8a82-5db1-8464-78eaa8077b10_x7z1b4c6)

### Accessing the database in the browser

I verified my database by logging into Adminer at localhost:8080 where I can see my empty postgreSQL database.

## Monitoring Container Logs

In this project extension, I'm going to check out the logs of my containers to understand what's happening - all using AI.

![Monitoring Container Logs](https://nextwork.ai/elated_pink_wise_bird/uploads/4b773c49-8a82-5db1-8464-78eaa8077b10_9y0z1a2b)

### What I learned from the logs

I checked my container logs without using Docker Desktop or the terminal. Instead, I prompted Cursor to use the Docker MCP tool to read and analyze the container logs.
