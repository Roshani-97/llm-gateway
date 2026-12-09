# llm-gateway

<[![CI](https://github.com/Roshani-97/llm-gateway/actions/workflows/ci.yml/badge.svg)](https://github.com/Roshani-97/llm-gateway/actions/workflows/ci.yml)>

An OpenAI-compatible gateway that sits between applications and LLM providers.
It retries transient failures, stops sending traffic to unhealthy providers with
a circuit breaker, and fails over automatically. Work in progress (Day 1 of 21).

## Run locally

    uv sync
    uv run uvicorn llm_gateway.main:app --reload
    uv run pytest