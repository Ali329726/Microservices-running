# Hero Vired – DevOps Microservices Project

## Project Overview

This project demonstrates a microservices-based application developed using Node.js, Express.js, Docker, and Docker Compose.

The application contains three independent services connected through an API Gateway.

## Project Structure

- **Microservices**
  - gateway-service
  - order-service
  - user-service
- **Screenshots** – Project setup and API testing screenshots
- **docker-compose.yml** – Docker Compose configuration
- **.gitignore** – Files excluded from version control
- **LICENSE** – Project license

## Technologies Used

- Node.js
- Express.js
- Axios
- Docker
- Docker Compose
- REST APIs

## Running Services and Port Configuration

The application uses the following three services:

| Service         | Container Port | Host Port |
| --------------- | -------------: | --------: |
| User Service    |           3000 |     13000 |
| Order Service   |           3002 |     13002 |
| Gateway Service |           3003 |     13003 |

### Reason for Port Changes

The original host ports 3000, 3002, and 3003 were unavailable due to Windows reserved port ranges on the development machine.

To avoid port conflicts, alternative host ports were configured:

- User Service: 13000
- Order Service: 13002
- Gateway Service: 13003

The internal container ports remain unchanged. Docker Compose maps the alternative host ports to the original container ports.

## API Endpoints

### User Service

- Health: http://localhost:13000/health
- Users: http://localhost:13000/users

### Order Service

- Health: http://localhost:13002/health
- Orders: http://localhost:13002/orders

### Gateway Service

- Health: http://localhost:13003/health
- Fetch Users: http://localhost:13003/api/users
- Fetch Orders: http://localhost:13003/api/orders
- Create Order: POST http://localhost:13003/api/orders

## Testing and Verification

The following operations were tested successfully:

- User Service health check
- Fetching users through the API Gateway
- Creating an order through the API Gateway
- Fetching orders through the API Gateway

## Project Status

The three configured services are running through Docker Compose and communicate over a dedicated Docker network.

**Project completed as part of the Hero Vired DevOps Skill Test.**
