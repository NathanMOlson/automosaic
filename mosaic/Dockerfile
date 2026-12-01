FROM ghcr.io/nathanmolson/odm:1c76813f7a6567f8723de5dd596fd865c02629e4

WORKDIR /code
COPY mosaic/requirements.txt ./
RUN pip install -r requirements.txt

COPY common ./
COPY mosaic ./

ENTRYPOINT ["python3", "mosaic.py"]
