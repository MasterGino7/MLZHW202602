FROM public.ecr.aws/lambda/python:3.13
COPY --from=ghcr.io/astral-sh/uv:latest /uv /bin/

RUN uv pip install --python 3.13 --target "${LAMBDA_TASK_ROOT}" --no-cache scikit-learn

COPY model.bin .
COPY lambda_function.py .

CMD ["lambda_function.lambda_handler"]