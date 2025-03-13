**项目里的Dockerfile是为了开发用的**，如果仅为了部署，可替换如下:

```dockerfile
FROM node:18.20-slim
WORKDIR /app
COPY . .
RUN npm install --production
EXPOSE 3000
CMD ["node", "server/app.js"]
```

具体可参考 https://github.com/gozeon/yapii/issues/13
