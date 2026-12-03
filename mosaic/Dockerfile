FROM ghcr.io/nathanmolson/odm:feb3534fedabc94dfcb71508517a6bf4850112b0

WORKDIR /code
COPY mosaic/requirements.txt ./
RUN pip install -r requirements.txt

COPY common ./
COPY mosaic ./

ENTRYPOINT ["python3", "mosaic.py"]
