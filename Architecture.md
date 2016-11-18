# Overview
![System Architecture](https://www.lucidchart.com/publicSegments/view/af055e98-5902-46ba-9d4b-56cfec73c63b/image.png)
edit link is [here](https://www.lucidchart.com/documents/edit/ef8ca10b-4d3d-4157-95cf-8e4c1da4a659/8)
***

# Implementation
The system is implemented by [Angular JS](angular.io) and [Play! Framework](playframework.com) following the [Actor model](http://doc.akka.io/docs/akka/current/scala/actors.html) design principle. The front-end and the back-end logic mainly implemented in the `neo` and `zion` module. We give a brief introduction about different modules.

## `neo`
The `neo` module is a `Play` Application that is the entrance of the system. It is a `Play` application that contains both front-end codes and the minimum server configurations to start the application. 

### Front-end
The front-end codes located in `neo/app/assets/` folder. The `app.js` is the entrance of the js. Each front-end component is implemented as a [Angular Directive](https://docs.angularjs.org/guide/directive), namely `searchbar`,`map`,`timeseries`, `sidebar`, `common`. The Angular service module in `common` is communicating with the back-end server by JSON request and response through web socket connection.

### Play Server
The entrance of the `Play` application is in the `neo/app/controllers/Application.scala`. Each front-end client is implemented as an `Actor` which will ask the cache and then ask database if not found. A design principle here is to keep this module as light as possible to start the server so that it will be easy to upgrade with the new `Play framework` or other front-end parts.

## `zion`
The `zion` module is responsible for translating the front-end request into database queries. It maintains the materialized views for datasets and generates multiple queries to views and original datasets, which will speed up the query processing time a lot. It also implemented using `Actor` model, by using which we are targeting to have a high available distribute back-end server.

## `noah`
The `noah` module is responsible for data cleaning and ingesting to database. Currently, it supports AsterixDB data feed. 

## `gnosis`
The `gnosis` module stores the hierarchical knowledges used in other modules. E.g., it can answer the question that which geolocation belongs to which city, which day belongs to which week, etc.
