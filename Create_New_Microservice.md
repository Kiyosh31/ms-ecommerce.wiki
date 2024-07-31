# How to successfully create a new microservice in this project

### Steps

1. Create folder in root

   ```console
   mkdir <folder-name>
   ```

2. Navigate to that folder and initiate `go module`

   ```console
   cd <folder-name>
   go mod init github.com/Kiyosh31/ms-ecommerce/<folder-name>
   ```

3. Add this new folder to `go work`

   ```console
   go 1.22.5

   use (
     ./gateway-api
     ./user-service
     ./product-service
     ./<folder-name>
   )
   ```

4. Generate folder structure
   ```
   ├── <foler-name>
   │   ├── <service>_types
   │   ├── config
   │   ├── Dockerfile
   │   ├── .dockerignore
   │   ├── go.mod
   │   ├── main.go
   │   ├── proto
   │   ├── service
   │   └── store
   ├── gateway-api
   │   ├── ...
   ├── go.work
   ├── go.work.sum
   ```

- `service_types`: here you will create your types for database or anything needed
- `config`: here is where you define your env vars
- `Dockerfile`: needed to create and run docker images in arch
- `.dockerignore`: needed to ignore not important things in docker images
- `main.go`: entrance point to the service
- `proto`: folder to create protobuf files
- `service`: folder to create the service and all its handlers
- `store`: folder to create database connection and operations

5. Go to `/k8s` folder and create a new file `<folder-name>.yml` copy and paste from other file just modifying the name to your folder name

6. Go to `Makefile` and create a command to compile `protobuf` files from your new service. In case you dont need protobuf omit this step.

Then go to `gateway-api` folder and inside generated folder create a new folder with the name of your service

7. Add your env vars to the `secrets.yml` file and dont forget to add them in <folder-name>.yml file too

```yaml
######################### NEW SERVICE #####################################
CART_SERVICE_GRPC_ADDR: ":3003" # Pod port where new service will run
```

Once you have your running port you have to add to gateway-api service secrets the direction to connect to this new service

```yaml
######################### GATEWAY API #####################################
GATEWAY_API_NEW_SERVICE_GRPC_ADDR: "cart-srv:3003"
```

and then make the needed code modifications to work properly

8. Go to `skaffold.yml` file in the root folder and add your new service
