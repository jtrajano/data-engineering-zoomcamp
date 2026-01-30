
FROM python:3.13.11-slim

# COPY LATEST uv 
COPY --from=ghcr.io/astral-sh/uv:latest /uv /bin/

# SET THE DEFAULT FOLDER PATH
WORKDIR /code

# SET THE PATH OF uv
ENV PATH="/code/.venv/bin:$PATH"

# COPY FILES
COPY pipeline.py pyproject.toml .python-version uv.lock ./

# INSTALL DEPENDENCIES
RUN uv sync --locked

#EXECUTE PYTHON FILE
ENTRYPOINT ["python","pipeline.py" ]