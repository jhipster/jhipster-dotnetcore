# generator-jhipster-dotnetcore

[English](README.md) | [简体中文](README.zh-CN.md)

[![NPM version][npm-image]][npm-url]
[![Documentation Status](https://readthedocs.org/projects/jhipsternet/badge/?version=latest)](https://jhipsternet.readthedocs.io/en/latest/?badge=latest)
[![Generator Build Status][github-actions-generator-image]][github-actions-generator-url]
[![Integration JWT Build Status][github-actions-integ-jwt-image]][github-actions-integ-jwt-url]
[![Integration OAUTH Build Status][github-actions-integ-oauth-image]][github-actions-integ-oauth-url]
[![build docker image][github-actions-docker-build-image]][github-actions-docker-build-url]
[![Dependency Status][shields-io-image]][shields-io-url]
[![Sonar Cloud Quality Gate][sonar-gate-image]][sonar-url]
[![Sonar Cloud Reliability Rate][sonar-reliability-image]][sonar-url]
[![Sonar Cloud Security Rate][sonar-security-image]][sonar-url]
[![Sonar Cloud Maintainability Rate][sonar-maintainability-image]][sonar-url]
[![Sonar Cloud Duplicated Code][sonar-duplication-image]][sonar-url]

> JHipster 蓝图

# 总体概览

JHipster 是 Java 世界中知名的用于生成现代应用程序的平台。
JHipster 提供了蓝图系统，可以覆盖生成器的默认行为。

JHipster.NET 是一个蓝图，它将原本由 Spring Boot 生成的后端替换为 ASP.NET Core 后端。前端可以使用所有常见语言（Angular、React、Vue.js）。

在 alpha 版本中，我们还可以为前端选择 [Blazor](https://github.com/jhipster/jhipster-dotnetcore/issues/165) 或 [Xamarin](https://github.com/jhipster/jhipster-dotnetcore/issues/488)。

此蓝图是 JHipster 的官方蓝图 [official-blueprints](https://www.jhipster.tech/modules/official-blueprints/)

# 文档

关于 `JHipster.NET` 的文档和信息可在[这里](https://jhipsternet.readthedocs.io/en/latest/)获取

关于 JHipster 的完整文档和信息可在[这里](https://www.jhipster.tech/)获取

# 示例项目分析

https://github.com/jhipster/jhipster-sample-app-dotnetcore

[![Sonar Cloud Quality Gate][sonar-sample-gate-image]][sonar-sample-url]
[![Sonar Cloud Coverage Rate][sonar-sample-coverage-image]][sonar-sample-coverage-url]
[![Sonar Cloud Reliability Rate][sonar-sample-reliability-image]][sonar-sample-url]
[![Sonar Cloud Security Rate][sonar-sample-security-image]][sonar-sample-url]
[![Sonar Cloud Maintainability Rate][sonar-sample-maintainability-image]][sonar-sample-url]
[![Sonar Cloud Duplicated Code][sonar-sample-duplication-image]][sonar-sample-url]

# 简介

这是一个 [JHipster](https://www.jhipster.tech/) 蓝图，旨在用于 JHipster 应用程序中。

# Gitter

https://gitter.im/JHipster-NET/jhipster-dotnetcore

# 安装

## 使用 NPM

要安装此蓝图：

```bash
npm install -g generator-jhipster-dotnetcore
```

要更新此蓝图：

```bash
npm update -g generator-jhipster-dotnetcore
```

## 使用 Yarn

要安装此蓝图：

```bash
yarn global add generator-jhipster-dotnetcore
```

要更新此蓝图：

```bash
yarn global upgrade generator-jhipster-dotnetcore
```

# 用法

要使用此蓝图，请运行以下命令

```bash
jhipster-dotnetcore
```

## 使用 Docker

构建 Docker 镜像：

```bash
docker build -t jhipster-generator-dotnetcore:latest .
```

创建一个用于生成服务的文件夹：

```bash
mkdir service
cd service
```

从镜像运行生成器以生成服务：

```bash
docker run -it --rm -v $PWD:/home/jhipster/app jhipster-generator-dotnetcore
```

## 🚦 当前功能

✅ 通用应用生成

- `jhipster-dotnetcore`
  - JWT : ✅
  - Oauth2 : ✅

✅ 实体生成

- `jhipster-dotnetcore <entity-name>`

✅ 支持 JDL 实体模型生成

- `jhipster-dotnetcore import-jdl my_file.jdl`

## 在 Docker 容器中运行生成的应用程序

1. 构建应用程序的 Docker 镜像

```bash
docker build -f "[Dockerfile path]" -t [An image name]:[A tag] "[Application root path]"
```

2. 在 Docker 容器中运行你的镜像

```bash
docker run -d -p [A host port]:8080 [Image name]:[Image tag]
```

3. 在浏览器中打开 `localhost:[Chosen host port]` 并尽情享受吧！:whale:

可以使用 Docker Compose 文件将数据库作为服务来启动应用程序。要构建镜像，请运行

```bash
docker compose -f docker/app.yml build
```

要启动服务，请使用

```bash
docker compose -f docker/app.yml up
```

如果使用 Oracle 数据库，请参阅[官方文档](https://github.com/oracle/docker-images/blob/main/OracleDatabase/SingleInstance/README.md)

## 持续集成

要为项目设置持续集成（CI），请运行 CI/CD 子生成器：

```bash
jhipster ci-cd
```

该命令会为多个 CI 平台生成配置文件。目前支持以下平台的模板：

- GitHub Actions
- GitLab CI/CD

# 许可证

Apache-2.0 © [JHipster.NET]()

[npm-image]: https://img.shields.io/npm/v/generator-jhipster-dotnetcore.svg
[npm-url]: https://npmjs.org/package/generator-jhipster-dotnetcore
[shields-io-image]: https://img.shields.io/librariesio/github/jhipster/jhipster-dotnetcore
[shields-io-url]: https://img.shields.io/librariesio/github/jhipster/jhipster-dotnetcore
[github-actions-generator-image]: https://github.com/jhipster/jhipster-dotnetcore/actions/workflows/generator.yml/badge.svg
[github-actions-generator-url]: https://github.com/jhipster/jhipster-dotnetcore/actions/workflows/generator.yml
[github-actions-integ-oauth-image]: https://github.com/jhipster/jhipster-dotnetcore/actions/workflows/test-integration-oauth.yml/badge.svg
[github-actions-integ-oauth-url]: https://github.com/jhipster/jhipster-dotnetcore/actions/workflows/test-integration-oauth.yml
[github-actions-integ-jwt-image]: https://github.com/jhipster/jhipster-dotnetcore/actions/workflows/test-integration-jwt.yml/badge.svg
[github-actions-integ-jwt-url]: https://github.com/jhipster/jhipster-dotnetcore/actions/workflows/test-integration-jwt.yml
[github-actions-docker-build-image]: https://github.com/jhipster/jhipster-dotnetcore/actions/workflows/build-docker-image.yml/badge.svg
[github-actions-docker-build-url]: https://github.com/jhipster/jhipster-dotnetcore/actions/workflows/build-docker-image.yml
[sonar-url]: https://sonarcloud.io/dashboard?branch=main&id=jhipster_jhipster-dotnetcore
[sonar-coverage-url]: https://sonarcloud.io/component_measures?branch=main&id=jhipster_jhipster-dotnetcore&metric=coverage&view=list
[sonar-gate-image]: https://sonarcloud.io/api/project_badges/measure?branch=main&project=jhipster_jhipster-dotnetcore&metric=alert_status
[sonar-coverage-image]: https://sonarcloud.io/api/project_badges/measure?branch=main&project=jhipster_jhipster-dotnetcore&metric=coverage
[sonar-reliability-image]: https://sonarcloud.io/api/project_badges/measure?branch=main&project=jhipster_jhipster-dotnetcore&metric=reliability_rating
[sonar-security-image]: https://sonarcloud.io/api/project_badges/measure?branch=main&project=jhipster_jhipster-dotnetcore&metric=security_rating
[sonar-maintainability-image]: https://sonarcloud.io/api/project_badges/measure?branch=main&project=jhipster_jhipster-dotnetcore&metric=sqale_rating
[sonar-duplication-image]: https://sonarcloud.io/api/project_badges/measure?branch=main&project=jhipster_jhipster-dotnetcore&metric=duplicated_lines_density
[sonar-sample-url]: https://sonarcloud.io/dashboard?branch=main&id=jhipster_jhipster-sample-app-dotnetcore
[sonar-sample-coverage-url]: https://sonarcloud.io/component_measures?branch=main&id=jhipster_jhipster-sample-app-dotnetcore&metric=coverage&view=list
[sonar-sample-gate-image]: https://sonarcloud.io/api/project_badges/measure?branch=main&project=jhipster_jhipster-sample-app-dotnetcore&metric=alert_status
[sonar-sample-coverage-image]: https://sonarcloud.io/api/project_badges/measure?branch=main&project=jhipster_jhipster-sample-app-dotnetcore&metric=coverage
[sonar-sample-reliability-image]: https://sonarcloud.io/api/project_badges/measure?branch=main&project=jhipster_jhipster-sample-app-dotnetcore&metric=reliability_rating
[sonar-sample-security-image]: https://sonarcloud.io/api/project_badges/measure?branch=main&project=jhipster_jhipster-sample-app-dotnetcore&metric=security_rating
[sonar-sample-maintainability-image]: https://sonarcloud.io/api/project_badges/measure?branch=main&project=jhipster_jhipster-sample-app-dotnetcore&metric=sqale_rating
[sonar-sample-duplication-image]: https://sonarcloud.io/api/project_badges/measure?branch=main&project=jhipster_jhipster-sample-app-dotnetcore&metric=duplicated_lines_density
