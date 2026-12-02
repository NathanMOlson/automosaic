FROM ghcr.io/nathanmolson/odm:ghcr.io/nathanmolson/odm:b7eb7ad08b2df9677581168a3d74e33e9b6bd2d5

WORKDIR /code
COPY mosaic/requirements.txt ./
RUN pip install -r requirements.txt

COPY common ./
COPY mosaic ./

ENTRYPOINT ["python3", "mosaic.py"]
