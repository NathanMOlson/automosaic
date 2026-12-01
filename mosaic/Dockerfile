FROM ghcr.io/nathanmolson/odm:f4959125c82aaa9e92c149022f96079595258843

WORKDIR /code
COPY mosaic/requirements.txt ./
RUN pip install -r requirements.txt

COPY common ./
COPY mosaic ./

ENTRYPOINT ["python3", "mosaic.py"]
