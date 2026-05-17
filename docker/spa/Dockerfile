FROM node:22

WORKDIR /app

RUN corepack enable \
 && corepack prepare yarn@stable --activate

USER node

# CMD ["tail", "-f", "/dev/null"]
CMD ["yarn", "dev", "--host", "0.0.0.0"]