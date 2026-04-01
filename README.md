#  Health Probes Lab — Quick Reference

## 1. Liveness Probe — HTTP GET (nginx)
kubectl apply -f liveness-http.yaml
kubectl describe pod liveness-http | grep -A8 Liveness
# Simulate failure:
kubectl exec liveness-http -- rm /usr/share/nginx/html/index.html
kubectl get pod liveness-http -w
# Pod restarts after 3 failed probes (RESTARTS increments)

## 2. Liveness Probe — Exec Command (busybox)
kubectl apply -f liveness-exec.yaml
# Pod creates /tmp/healthy, deletes after 30s
kubectl get pod liveness-exec -w
# time-to-restart = initialDelaySeconds + (failureThreshold × periodSeconds)

## 3. Readiness Probe — Deployment (nginx)
kubectl apply -f ready-demo.yaml
kubectl expose deployment ready-demo --port=80
kubectl get endpoints ready-demo
# Break nginx on one pod:
kubectl exec <pod-name-0> -- rm /usr/share/nginx/html/index.html
kubectl get endpoints ready-demo
# Pod not restarted, just removed from service endpoints

## 4. Startup Probe — Slow app
kubectl apply -f slow-app.yaml
kubectl describe pod slow-app | grep -A6 -E 'Liveness|Startup'
# max startup time = failureThreshold × periodSeconds
# Liveness probe inactive while startup probe is running

## 5. Production Pod — All 3 Probes (nginx)
kubectl apply -f production-app.yaml
kubectl describe pod production-app | grep -E 'Liveness|Readiness|Startup' -A8
kubectl get pod production-app
kubectl describe pod production-app | grep -A20 Events
# READY=1/1 (readiness passed), RESTARTS=0 (liveness happy)
# Probe order: Startup → Liveness → Readiness
# To give app 5 min to start, increase startupProbe failureThreshold × periodSeconds
