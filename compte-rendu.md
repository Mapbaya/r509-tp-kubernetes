# Compte-rendu TP Kubernetes

Les fichiers YAML sont dans le dossier TP.

## Partie 1

### Namespaces

J'ai créé les 3 namespaces en YAML.

```bash
kubectl get namespaces
```

![namespaces avant](img/captures/01-namespaces-avant.png)

```bash
kubectl apply -f TP/front/namespace.yml
kubectl apply -f TP/middle/namespace.yml
kubectl apply -f TP/database/namespace.yml
kubectl describe namespace front
kubectl get namespaces
```

![namespaces après](img/captures/02-namespaces-apres.png)

### Nginx

J'ai modifié les fichiers d'exemple du prof : nom nginx, 2 replicas, image nginx:1.27.1-alpine, service nginx sur le port 8383.

```bash
kubectl apply -n front -f TP/front/nginx-deployment.yml
kubectl apply -n front -f TP/front/nginx-service.yaml
kubectl get events -n front
kubectl get pods -n front
```

Les 2 commandes pour vérifier :
- kubectl get events -n front
- kubectl get pods -n front

Le port 8080 était déjà utilisé sur mon PC, donc j'ai fait :

```bash
kubectl port-forward -n front svc/nginx 18080:8383
```

![page nginx](img/captures/03-nginx-accueil.png)

Question 7 : les pointillés violets, c'est le Deployment. Il gère les 2 pods.

Question 8 : les autres pointillés, c'est le Service. Il envoie les requêtes vers les pods avec le label app: reverse-proxy.

## Partie 2

### MySQL

Mots de passe : wordpress et rootpass.

```bash
echo -n 'wordpress' | base64
echo -n 'rootpass' | base64
kubectl apply -n database -f TP/database/mysql-secret.yml
kubectl apply -n database -f TP/database/mysql-configmap.yml
kubectl apply -n database -f TP/database/mysql-service.yml
kubectl apply -n database -f TP/database/mysql-statefulset.yml
kubectl get pods -n database
kubectl exec -n database mysql-0 -- env | grep MYSQL_
```

![variables mysql](img/captures/04-mysql-env.png)

### WordPress

```bash
kubectl apply -f TP/middle/wordpress-pv.yml
kubectl apply -n middle -f TP/middle/wordpress-pvc.yml
kubectl apply -n middle -f TP/database/mysql-secret.yml
kubectl apply -n middle -f TP/database/mysql-configmap.yml
kubectl apply -n middle -f TP/middle/wordpress-deployment.yml
kubectl apply -n middle -f TP/middle/wordpress-service.yml
kubectl get pods -n middle
kubectl exec -n middle wordpress-6c49f84679-kcr6d -- env | grep WORDPRESS_DB_
```

Dans le sujet c'était écrit Secret mysql-configmap, mais c'est une ConfigMap, donc je l'ai déployée comme ConfigMap.

![variables wordpress](img/captures/05-wordpress-env.png)

### Nginx reverse proxy

```bash
kubectl apply -n front -f TP/front/nginx-cm.yml
kubectl apply -n front -f TP/front/nginx-deployment.yml
kubectl port-forward -n front svc/nginx 18080:8383
```

![page wordpress](img/captures/06-wordpress-accueil.png)

### Vérifications

Les ressources sont dans le bon namespace ?
```bash
kubectl get all -n front
kubectl get all -n middle
kubectl get all -n database
```

Pourquoi ConfigMap et Secret MySQL dans middle et database ?
MySQL en a besoin dans database. WordPress en a besoin dans middle pour se connecter à MySQL.

Les pods sont démarrés ?
```bash
kubectl get pods -n front
kubectl get pods -n middle
kubectl get pods -n database
```

Si un pod est en erreur :
```bash
kubectl get events -n <namespace>
kubectl logs <nom-du-pod> -n <namespace>
```

## Partie 3

### CronJob

```bash
kubectl apply -f TP/partie3/cronjob.yml
kubectl get cronjob
kubectl get jobs
kubectl get pods
```

### HPA

Il fallait activer metrics-server, sinon le HPA ne voit pas le CPU.

```bash
minikube addons enable metrics-server
kubectl apply -f TP/partie3/application.yml
kubectl apply -f TP/partie3/hpa-application.yml
```

Résultat souhaité : au repos 1 pod. Si le CPU dépasse 20%, le HPA rajoute des pods, max 5. Quand ça s'arrête, on revient à 1.

```bash
kubectl expose deployment mon-application --port=80 --type=LoadBalancer
kubectl get hpa
```

Colonnes de kubectl get hpa :
- NAME : nom du HPA
- REFERENCE : le Deployment
- TARGETS : CPU actuel / CPU demandé
- MINPODS : mini de pods
- MAXPODS : max de pods
- REPLICAS : nombre de pods maintenant
- AGE : depuis quand

Pour la charge :

```bash
kubectl run -i --tty simulation-utilisateur --image=busybox /bin/sh
while true; do wget -q -O- http://mon-application.default.svc.cluster.local; done
```

![hpa sous charge](img/captures/p3-01-hpa-charge.png)

Oui le HPA a marché : CPU à 32%, et un 2ème pod est apparu. J'ai pas eu besoin de le modifier.

## Partie 4

1. B
2. B
3. A
4. B
5. B
6. B
7. B
8. A
9. A
10. C
11. B
12. C
13. C
14. B
15. A
Bonus : C

## Partie 5

```bash
kubectl apply -f TP/prod-app/namespace.yml
kubectl apply -f TP/prod-app/app-deployment.yml
kubectl apply -f TP/prod-app/app-service.yml
kubectl port-forward -n prod-app svc/hello-kubernetes 18080:8080
```

![hello kubernetes](img/captures/08-hello-kubernetes.png)

Quand je rafraîchis, le nom du pod ne change pas toujours. Avec le port-forward on tombe souvent sur le même pod. Dans le cluster, le Service répartit quand même sur les 3 pods.

J'ai ajouté les requests/limits du sujet. Le pod est Burstable, parce que requests et limits ne sont pas pareils. C'est mieux que BestEffort, sinon le pod peut prendre trop de ressources ou être arrêté en premier.

Pour les probes, le sujet demande /healthz et /ready. J'ai testé, l'image répond 404 sur ces pages. Du coup les pods restaient pas Ready.

![describe probe](img/captures/09-readiness-describe.png)

![events probe](img/captures/09b-readiness-events.png)

J'ai mis les probes sur /, ça marche. J'ai laissé initialDelaySeconds: 10 sur la readiness.

Si l'appli bloque sans planter, la livenessProbe échoue et Kubernetes redémarre le conteneur.

Si la liveness échoue, le conteneur est redémarré. Si la readiness échoue, le pod reste allumé mais le Service ne lui envoie plus de trafic.

Ensuite j'ai passé l'image en 1.10.1 :

```bash
kubectl apply -f TP/prod-app/app-deployment.yml
kubectl get pods -n prod-app -w
```

![rolling update](img/captures/10-rolling-update.png)

![rolling update suite](img/captures/10b-rolling-update.png)

La readinessProbe sert pendant le RollingUpdate : Kubernetes attend que le nouveau pod soit prêt avant de lui envoyer du trafic. Les anciens pods restent dispo, donc le site coupe pas.

Pour le preStop, au premier delete le pod avait déjà disparu quand j'ai fait get. Avec --wait=false on voit bien Terminating.

```bash
kubectl delete pod hello-kubernetes-5945df7857-9g28l -n prod-app --wait=false
kubectl get pod hello-kubernetes-5945df7857-9g28l -n prod-app
```

![prestop](img/captures/11-prestop-terminating.png)

Le preStop laisse un peu de temps avant l'arrêt. Dans une vraie appli, ça sert à finir les requêtes en cours.

curl n'est pas dans l'image, donc kubectl exec avec curl marche pas. J'ai utilisé kubectl debug avec busybox, puis wget.

```bash
kubectl debug -it hello-kubernetes-5945df7857-d9zv5 -n prod-app --image=busybox --target=hello-kubernetes
wget -O - localhost:8080
```

![debug](img/captures/12-debug-wget.png)

C'est mieux que de mettre curl, ping et vim dans l'image de prod. On ajoute les outils seulement quand on debug, l'image reste plus simple.
