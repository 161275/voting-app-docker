About the project
5 components: voting-app front-end -> redis(local storage) -> worker node -> postgeess -> result fronted

1. simple docker application
   -> build voting-app frontend, workernode, result app images and pushed on DockerHub
   -> created the docker-compose and linked all the components with their service name
   -> assign ports to frontend containers to listen from localhost

2. converted into kubernetes for scalability and reliability
   2.1 only pods and services
       -> created 5 pods for five components using container image we created and pushed on dockerhub
       -> created service.yaml for linking pods using ports target port and service object port
          -> voting-app front-end (Nodeport)
          -> redis (clusterIP default) connect voting-app to redis container on 6379 port inside matchlable pod(redis). also connect worker-node with redis to get info.
          -> db (clusterIP default) connect result-app to postgres container on  port 5432 inside matchlable pod(db). also connect worker-node with redis to post info.
          -> result-app service (NodePort) listen from localhost and target to result app container on port 80 inside matchlabel pod result
    2.2 use deploymet to create pods for scalability and reliability and smooth application upgrade 
       
   
