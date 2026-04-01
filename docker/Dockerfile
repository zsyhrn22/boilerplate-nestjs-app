# ---------- BASE STAGE ----------
FROM node:22-alpine AS base

WORKDIR /app

COPY package*.json ./
RUN npm ci


# ---------- BUILD STAGE ----------
FROM base AS builder

COPY . .
RUN npm run build


# ---------- PRODUCTION STAGE ----------
FROM node:22-alpine AS production

ENV NODE_ENV=production
WORKDIR /app

COPY package*.json ./
RUN npm ci --omit=dev && npm cache clean --force

COPY --from=builder /app/dist ./dist

USER node
EXPOSE 3000

CMD ["node", "dist/main.js"]


# ---------- DEVELOPMENT STAGE ----------
FROM base AS development

ENV NODE_ENV=development

COPY . .

EXPOSE 3000

CMD ["npm", "run", "start:dev"]
