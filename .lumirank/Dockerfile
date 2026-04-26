# Minimal static-server image used by LumiRank to preview a repo.
# The repo is mounted at /app at runtime, so any file edits the agent makes
# are reflected without rebuilding the image. The container listens on 3000.
FROM node:20-alpine

WORKDIR /app
RUN npm install -g serve@14

EXPOSE 3000
CMD ["serve", "-s", ".", "-l", "3000"]
