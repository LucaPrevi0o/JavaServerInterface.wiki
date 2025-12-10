# JavaServerInterface
The `JavaServerInterface` package provides an extensible and protocol-independent framework for client/server application development.

The main focus of this framework is offering a set of tools that can be implemented in any real-case scenario, regardless of the protocol, the transport layer, and the type of data that is handled inside the communication system.
The main features are the `Server` and `Client` classes, which are completely independent of any implementation detail, and provide only the main functionality that any server or client should have: **send** and **receive** messages.

On top of those abstract behavioural descriptions, a set of pre-configured implementations is already developed, in order to offer complete freedom in choosing the best solution for any possible scenario.
For example, `ConnectionServer` is the container class for any possible server implementation that relies on a TCP socket-based communication, with `HttpServer` and `DatabaseServer` being just a couple of the high-level implementations already built-in inside this framework.

## Before use
> [!WARNING] 
> **DISCLAIMER** - Educational purpose
> 
> This project is currently built for *educational purpose*, and is **NOT** production-ready.
> Any deployment of code based on this package is **at your own risk**, and highly discouraged.
> A lot of important features, such as security checks and safety measures for privacy, are not in the scope of this project for now.
>
> Further implementations of this framework **may** include production-ready solutions.
> See the [Changelog]() for a *full list* of official releases.

## Overview
The entire project is built with a couple of basic objectives:
* *Modularity*: the ability of building small, re-usable, interchangable components that allow for custom server architectures to be created at any time
* *Separation*: the integration of small, specified components that describe the general behaviour, and specific implementations for every component with specific needs (transport protocols, message scheme...)
* *Abstraction* and *inheritance*: the vast majority of the pre-defined components is declared as abstract, in order to generalize the behaviour as much as possible, leaving only the implementation-specific features to the concrete instances of every component (usually as required methods, inherited from the abstract interface)

In this way, the user is just left with the task of creating the business logic for the server-based application, without needing to think to the implementation details at any time.
For this reason, when a simple architecture (such as an HTTP route-based server) is needed, the development is as simple as implementing the application logic for the single routes.
When a custom architecture is needed, though, a specific implementation for the architecture can be developed in a short time, handling just the specific details of the required component, without needing to describe from scratch the whole server instance.

Another fundamental focus point of this project is being **independent** and **fully-contained**.
This means that everything that is needed to handle the architecture development is provided inside this package, as a standalone dependency that doesn't rely on any external component.
Dependency managers (such as Maven or Gradle) are thus not needed to work with this framework, leaving out all of the problems related to specific configuration files or missing classes.

## Features
> [!NOTE]
> This feature list is relative to the latest release, and is frequently subject to change whenever a new implementation is ready.
> Refer to the [Changelog]() to see the *full list* of implemented features.

A list of already implemented solutions within this framework is:
* Route-based HTTP server for static or dynamic HTML responses
* MySQL-specific database handler

