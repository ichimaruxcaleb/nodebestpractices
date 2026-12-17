# 使用 node 命令而非 npm 启动容器

## 一段话说明

我们经常在代码示例中看到人们使用 `CMD 'npm start'` 来启动应用，这其实是一个糟糕的实践。`npm` 可执行程序不会向你的应用转发系统信号，从而导致无法实现优雅停机（参见[优雅停机](/sections/docker/graceful-shutdown.md)）。如果你使用了子进程，当应用意外终止时这些子进程将无法被正确清理，进而在宿主机上留下僵尸进程。此外，`npm start` 还会平白无故多出一个额外进程，没有任何收益。正确的启动方式是使用 `CMD ['node','server.js']`。如果你的应用会派生子进程，还应将 `TINI` 用作容器的 entrypoint。

### 代码示例 - 使用 Node 启动

```dockerfile
FROM node:12-slim AS build

WORKDIR /usr/src/app
COPY package.json package-lock.json ./
RUN npm ci --production && npm clean cache --force

CMD ["node", "server.js"]
```


### 代码示例 - 使用 Tini 作为 entrypoint

```dockerfile
FROM node:12-slim AS build

# 如果使用子进程，请添加 Tini
ENV TINI_VERSION v0.19.0
ADD https://github.com/krallin/tini/releases/download/${TINI_VERSION}/tini /tini
RUN chmod +x /tini

WORKDIR /usr/src/app
COPY package.json package-lock.json ./
RUN npm ci --production && npm clean cache --force

ENTRYPOINT ["/tini", "--"]

CMD ["node", "server.js"]
```

### 反模式

使用 npm start
```dockerfile
FROM node:12-slim AS build

WORKDIR /usr/src/app
COPY package.json package-lock.json ./
RUN npm ci --production && npm cache clean --force

# 不要这样做！
CMD "npm start"
```

以单个字符串形式调用 node 会启动一个 bash/ash shell 进程来执行命令，这几乎与使用 `npm` 没有区别

```dockerfile
FROM node:12-slim AS build

WORKDIR /usr/src/app
COPY package.json package-lock.json ./
RUN npm ci --production && npm clean cache --force

# 不要这样做，这会启动 bash
CMD "node server.js"
```

使用 npm 启动时的进程树如下所示：
```console
$ ps falx
  UID   PID  PPID   COMMAND
    0     1     0   npm
    0    16     1   sh -c node server.js
    0    17    16    \_ node server.js
```
多出来的这两个进程没有任何好处。

参考来源：


https://maximorlov.com/process-signals-inside-docker-containers/


https://github.com/nodejs/docker-node/blob/master/docs/BestPractices.md#handling-kernel-signals
