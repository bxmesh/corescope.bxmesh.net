# The Discord relay: posts new messages from CoreScope's decoded channels to Discord webhooks
# (relay.py). Python's standard library only, nothing installed. Python 3.15.2 on Debian trixie,
# pinned by digest (Docker Hub, read 2 November 2026).
FROM python:3.15.3-slim-trixie@sha256:b70a7fb3e60ceaf202ec9643be7d05cfddd334840ec58c54cda64242d743e41d
COPY relay.py /app/relay.py
USER 10001:10001
ENTRYPOINT ["python", "-u", "/app/relay.py"]
