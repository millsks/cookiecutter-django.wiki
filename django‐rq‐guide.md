# Redis + RQ + Django-RQ Learning Guide (Pixi + Conda-Based Setup)

## Table of Contents

1. [Goals & Prerequisites](#1-goals--prerequisites)

2. [High-Level Architecture](#2-high-level-architecture)

3. [Environment Setup with Pixi](#3-environment-setup-with-pixi)

4. [Redis Fundamentals](#4-redis-fundamentals)

5. [RQ (Python Redis Queue)](#5-rq-python-redis-queue)

6. [Django-RQ](#6-django-rq)

7. [End-to-End Example Flow](#7-end-to-end-example-flow)

8. [Common Patterns & Best Practices](#8-common-patterns--best-practices)

9. [Troubleshooting & Debugging](#9-troubleshooting--debugging)

10. [Reference Links](#10-reference-links)

11. [New Developer Onboarding Checklist (Pixi + Redis + RQ + Django-RQ)](#11-new-developer-onboarding-checklist-pixi--redis--rq--django-rq)

---

## 1\. Goals & Prerequisites

**Goal:**\
Be comfortable using **Redis**, **RQ**, and **Django-RQ** to run background jobs in a Django app, using **Pixi** as the single source of truth for:

- Python dependencies

- Redis installation

- Task orchestration (Pixi tasks)

**You should already know:**

- Python basics (functions, virtualenv/venv concepts, but Pixi will replace venv).

- Django basics (views, models, settings, [manage.py](http://manage.py)).

- Basic CLI usage.

---

## 2\. High-Level Architecture

- **Redis**: In-memory data store, installed and run via Pixi (Conda package).

- **RQ**: Python library implementing a job queue backed by Redis.

- **Django-RQ**: Django integration for RQ (admin, settings, management commands).

- **Pixi**: Manages environment (Conda + pip packages) and tasks (for running server, Redis, workers, etc.).

**Typical flow:**

1. A Django view / signal / management command calls `queue.enqueue(my_task, ...)`.

2. The job is serialized and pushed into Redis.

3. An RQ worker (run via `pixi run rqworker`) pulls jobs and executes them.

4. Job state and result live in Redis, inspectable via Django-RQ admin UI.

---

## 3\. Environment Setup with Pixi

### 3.1 Example `pixi.toml`

You can adapt as needed; this is a good starting point for a Django + Redis + RQ project.

```toml
[project]
name = "django-rq-demo"
version = "0.1.0"
description = "Django project using Redis, RQ, and Django-RQ managed by Pixi."
authors = ["Your Name <you@example.com>"]

[project.dependencies]
python = ">=3.10,<3.13"
django = ">=4.2,<6.0"
redis-py = "*"      # Redis Python client; often published as `redis` on PyPI
rq = "*"
django-rq = "*"

# Install Redis server via conda (through pixi)
redis-server = "*"  # actual name depends on channel; see note below

[project.channels]
# Adjust depending on your preferences, e.g.:
# - conda-forge is recommended for redis and many tools.
# - "pypi" is handled through pixi's pypi support.
conda-forge = "*"
# pypi = "*"  # uncomment if you're using pure PyPI deps via pixi

[tasks]
# Start Redis server from within the pixi environment.
# The actual command may differ slightly depending on the redis package.
redis = "redis-server --save '' --appendonly no"

# Run Django dev server
runserver = "python manage.py runserver 0.0.0.0:8000"

# Run RQ worker using Django integration (Django-RQ)
rqworker = "python manage.py rqworker default"

# Run RQ scheduler (for scheduled jobs)
rqscheduler = "python manage.py rqscheduler"

# Example: run tests
test = "pytest"

[environments]
default = { features = [], solve-group = "default" }
```

> **Note on Redis Conda package name**\
> The Redis server package name can vary by channel (`redis`, `redis-server`, etc.).
>
> - On **conda-forge**, it's commonly `redis`. If so, change the dependency to:
>
>   ```toml
>   redis = "*"
>   ```
>
>   and the task command to:
>
>   ```toml
>   redis = "redis-server --save '' --appendonly no"
>   ```
>
> Check the channel docs and adjust the dependency and `redis` task accordingly.

### 3.2 Creating / Updating the Environment

From the project root (where `pixi.toml` lives):

```bash
pixi install
```

This will:

- Create the environment,

- Install Django, Redis server, RQ, Django-RQ, etc.

### 3.3 Running Services via Pixi

Start Redis:

```bash
pixi run redis
```

Run Django dev server in another terminal:

```bash
pixi run runserver
```

Run an RQ worker:

```bash
pixi run rqworker
```

Run the scheduler (optional):

```bash
pixi run rqscheduler
```

All of these run inside the same Pixi-managed environment, ensuring compatible versions.

---

## 4\. Redis Fundamentals

You don't need deep Redis expertise; focus on:

- **Data types**:
  - Strings

  - Lists (used for queues)

- **Core operations**:
  - `SET` / `GET`

  - `LPUSH` / `BRPOP`

Quick hands-on (within Pixi env):

```bash
pixi run redis  # in terminal 1
# in terminal 2:
pixi run python -m pip install redis  # or via pixi deps if not already installed
pixi run python
```

Then in Python:

```python
from redis import Redis

r = Redis(host="localhost", port=6379, db=0)
r.set("mykey", "hello")
print(r.get("mykey"))  # b'hello'

r.lpush("myqueue", "job1")
print(r.rpop("myqueue"))  # b'job1'
```

That's the primitive that RQ builds on top of.

---

## 5\. RQ (Python Redis Queue)

### 5.1 Core Concepts

- **Queue**: Named Redis list.

- **Job**: Python callable + args stored in Redis.

- **Worker**: Process that polls queues and executes jobs.

- **Result backend**: Job status + result kept in Redis.

### 5.2 Minimal RQ Example (non-Django, Pixi env)

`tasks.py`:

```python
import time

def add(x, y):
    time.sleep(5)
    return x + y
```

Enqueue a job (within Pixi env):

```bash
pixi run python
```

```python
from redis import Redis
from rq import Queue
from tasks import add

redis_conn = Redis(host="localhost", port=6379, db=0)
q = Queue("default", connection=redis_conn)

job = q.enqueue(add, 2, 3)
print(job.id)
print(job.get_status())
```

Run a worker (separate terminal):

```bash
pixi run rqworker  # uses `python manage.py rqworker` if you integrate with Django
# or raw RQ:
# pixi run rq worker default
```

Then inspect result:

```python
from rq.job import Job
job = Job.fetch(job.id, connection=redis_conn)
print(job.result)
```

### 5.3 RQ Features to Learn

- Retries:\
  `queue.enqueue(func, args..., retry=Retry(max=3, interval=[10, 30, 60]))`

- Timeouts:\
  `queue.enqueue(func, args..., job_timeout=300)`

- Dependencies:\
  `queue.enqueue(step2, depends_on=job1)`

---

## 6\. Django-RQ

[Django-RQ GitHub](https://github.com/rq/django-rq)[ (https://github.com/rq/django-rq)](https://github.com/rq/django-rq "url-only")

### 6.1 Django Settings

1. Add to `INSTALLED_APPS` (`settings.py`):

```python
INSTALLED_APPS = [
    # ...
    "django_rq",
]
```

1. Configure Redis queues using env settings (Pixi ensures Redis is installed; your app still connects via host/port):

```python
DJANGO_RQ = {
    "default": {
        "HOST": "localhost",
        "PORT": 6379,
        "DB": 0,
        "DEFAULT_TIMEOUT": 360,
        "PASSWORD": None,
    },
}
```

1. Wire up URLs:

```python
# urls.py
from django.urls import path, include

urlpatterns = [
    # ...
    path("django-rq/", include("django_rq.urls")),
]
```

1. Run migrations & server (Pixi):

```bash
pixi run python manage.py migrate
pixi run runserver
```

Visit `/django-rq/` to see queues, jobs, and failed jobs.

### 6.2 Defining and Enqueuing Jobs

`myapp/tasks.py`:

```python
import time
from django.core.mail import send_mail
from django.contrib.auth import get_user_model

User = get_user_model()

def send_welcome_email(user_id):
    user = User.objects.get(id=user_id)
    time.sleep(2)  # simulate slow work
    send_mail(
        subject="Welcome!",
        message="Thanks for signing up.",
        from_email="no-reply@example.com",
        recipient_list=[user.email],
    )
```

Enqueue in a view:

```python
# myapp/views.py
from django.http import HttpResponse
import django_rq

from .tasks import send_welcome_email

def register(request):
    # ... create user ...
    user = ...  # however you create/save the user

    queue = django_rq.get_queue("default")
    job = queue.enqueue(send_welcome_email, user.id)

    return HttpResponse(f"User registered; job {job.id} enqueued")
```

### 6.3 Workers & Scheduler via Pixi

Workers:

```bash
pixi run rqworker
# expands to: python manage.py rqworker default
```

Scheduler (for delayed / periodic tasks):

```bash
pixi run rqscheduler
# expands to: python manage.py rqscheduler
```

Configure periodic jobs in Django-RQ by using `rq-scheduler` features—often done programmatically or via a separate scheduler process.

---

## 7\. End-to-End Example Flow

**Use case:** Asynchronous welcome emails in Django, all orchestrated with Pixi.

1. Dev environment:

- `pixi install`

- `pixi run redis`

- `pixi run runserver`

- `pixi run rqworker`

1. User signs up through Django.

2. View enqueues `send_welcome_email(user.id)` on `default` queue.

3. Job gets stored in Redis.

4. Worker (via `rqworker` task) picks up and sends the email.

5. You inspect job status via `/django-rq/`.

Everything is controlled by `pixi.toml` and `pixi run ...` commands.

---

## 8\. Common Patterns & Best Practices

### 8.1 With Pixi

- Keep **all project commands** in `[tasks]`:
  - `redis`, `runserver`, `rqworker`, `rqscheduler`, `test`, `lint`, etc.

- Use **one Pixi environment** per project; avoid ad-hoc `pip install` outside Pixi.

- Include `pixi.toml` in your repo as part of infrastructure-as-code.

### 8.2 Job Design

- Pass **primary keys** to jobs, not model instances.

- Make jobs **idempotent** where possible (safe to rerun).

- Let exceptions bubble up so you see them in Django-RQ's failed jobs.

### 8.3 Operations

- For local dev, `pixi run redis` is fine.

- For production:
  - You may still use system Redis (e.g., managed service), but your dev environment remains consistent thanks to Pixi.

  - Keep queue and worker commands in a Procfile or systemd units referencing the Pixi environment or equivalent container.

---

## 9\. Troubleshooting & Debugging

1. **"Connection refused" to Redis**

- Is `pixi run redis` running?

- Is your `HOST` / `PORT` in `DJANGO_RQ` correct?

1. **Jobs never run**

- Is worker running (`pixi run rqworker`)?

- Same queue name (`default`) in both `enqueue` and worker command?

1. **Import errors in workers**

- Ensure `tasks.py` is importable (`myapp.tasks`).

- Use absolute imports.

1. **Django config not loaded in workers**

- Use `python manage.py rqworker`, not `rq worker` directly (Pixi task already does this).

1. **Redis package mismatch**

- Confirm the correct Conda package for Redis server on your chosen channel and ensure the `redis` (task command) matches the installed binary name.

---

## 10\. Reference Links

**Pixi**

- Docs: [https://pixi.sh](https://pixi.sh)

**Redis**

- Official site: [https://redis.io](https://redis.io)

- Commands: [https://redis.io/commands](https://redis.io/commands)

**RQ**

- Docs: [https://python-rq.org](https://python-rq.org)

- GitHub: [https://github.com/rq/rq](https://github.com/rq/rq)

**Django-RQ**

- GitHub: [https://github.com/rq/django-rq](https://github.com/rq/django-rq)

- Docs: [https://django-rq.readthedocs.io](https://django-rq.readthedocs.io)

**Django**

- Docs: [https://docs.djangoproject.com](https://docs.djangoproject.com)

---

## 11\. New Developer Onboarding Checklist (Pixi + Redis + RQ + Django-RQ)

A step-by-step checklist for getting a new dev environment running.

### 11.1 One-Time Setup (Machine-Level)

1. \[ \] **Install Pixi**

- Follow the official instructions: [https://pixi.sh](https://pixi.sh)

- Verify install:

  ```bash
  pixi --version
  ```

1. \[ \] **(Optional) Install Git & Editor**

- Git: via your OS package manager.

- Recommended editors: VS Code, PyCharm, etc.

---

### 11.2 Project Checkout

1. \[ \] **Clone the repository (your fork or main repo)**

```bash
git clone <your-repo-url>.git
cd <your-repo-name>
```

1. \[ \] **Ensure `pixi.toml` is present**

- You should see a `pixi.toml` file in the project root.

- Open it to confirm dependencies and tasks (e.g., `redis`, `runserver`, `rqworker`).

---

### 11.3 Create / Update the Pixi Environment

1. \[ \] **Install dependencies via Pixi**

```bash
pixi install
```

This will create/update the environment and install:

- Python + Django

- Redis server (via conda)

- RQ

- Django-RQ

- Any other project dependencies

1. \[ \] **(Optional) Verify dependencies**

```bash
pixi run python -c "import django, redis, rq, django_rq; print('OK')"
```

---

### 11.4 Start Redis (via Pixi)

1. \[ \] **Run Redis server**

In Terminal 1:

```bash
pixi run redis
```

Notes:

- Keep this terminal open; Redis needs to stay running.

- If the command fails, verify the Redis package/binary name matches `pixi.toml`.

1. \[ \] **Verify Redis is reachable (optional)**

In Terminal 2:

```bash
pixi run python -c "from redis import Redis; print(Redis(host='localhost', port=6379).ping())"
# Expected output: True
```

---

### 11.5 Django Setup

1. \[ \] **Apply database migrations**

```bash
pixi run python manage.py migrate
```

1. \[ \] **Create a superuser (for admin & django-rq UI)**

```bash
pixi run python manage.py createsuperuser
```

1. \[ \] **Run the Django development server**

In Terminal 2:

```bash
pixi run runserver
# usually serves on http://127.0.0.1:8000
```

1. \[ \] **Verify the app is reachable**

- Visit `http://127.0.0.1:8000/`

- Log into `/admin/` with your superuser.

---

### 11.6 Start RQ Worker and Scheduler

1. \[ \] **Start an RQ worker**

In Terminal 3:

```bash
pixi run rqworker
# expands to: python manage.py rqworker default
```

- This will process jobs from the `default` queue.

1. \[ \] **(Optional) Start RQ scheduler**

In Terminal 4 (if you use scheduled jobs):

```bash
pixi run rqscheduler
# expands to: python manage.py rqscheduler
```

---

### 11.7 Verify Background Jobs

1. \[ \] **Trigger a test job**

- Perform an action in the app that enqueues a job (e.g., user signup that calls `send_welcome_email`).

- Or run a management command that enqueues a test task.

1. \[ \] **Confirm the worker logs show job execution**

- Check Terminal 3 (worker): you should see the job being picked up and completed.

1. \[ \] **Inspect jobs via Django-RQ UI**

- Visit `http://127.0.0.1:8000/django-rq/`

- Check:
  - Queues

  - Completed jobs

  - Failed jobs (if any)

---

### 11.8 Daily Workflow Summary

For day-to-day development, the typical terminal setup is:

- **Terminal 1**:

  ```bash
  pixi run redis
  ```

- **Terminal 2**:

  ```bash
  pixi run runserver
  ```

- **Terminal 3**:

  ```bash
  pixi run rqworker
  ```

- **Terminal 4 (optional)**:

  ```bash
  pixi run rqscheduler
  ```
