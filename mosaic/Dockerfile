FROM ghcr.io/nathanmolson/odm:9beae2704f30eb9ebb05c3ab2e0ddc275d147959

WORKDIR /code
COPY mosaic/requirements.txt ./
RUN pip install -r requirements.txt

COPY common ./
COPY mosaic ./

ENTRYPOINT ["python3", "mosaic.py"]
