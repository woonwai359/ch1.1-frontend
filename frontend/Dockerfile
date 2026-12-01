FROM node:22-alpine AS builder

WORKDIR /app
COPY . .
RUN npm ci
RUN npm run build

FROM nginx:1.27-alpine

COPY --from=builder /app/dist/spa/ /usr/share/nginx/html/
# คัดลอกการตั้งค่า Nginx เพื่อเสิร์ฟ SPA และส่งต่อคำขอ /api/ ไปยัง backend
COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
