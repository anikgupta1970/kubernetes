kubectl apply -f mongo-config.yaml
kubectl apply -f mongo-secret.yaml

kubectl apply -f mongo.yaml
kubectl apply -f webapp.yaml


kubectl get pods
kubectl get all 
kubectl get configmap
kubectl get secret