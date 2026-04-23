FROM node:20 As  builder
WORKDIR /app
COPY . .
RUN npm install && npm run build
FROM nginx:alpine
COPY --from=builder  /app/dist/frontend/browser /usr/share/nginx/html
EXPOSE 80
CMD [ "nginx", "-g", "deamon off;" ]
