# Rendu — Atelier Kubernetes

**Nom / Prénom :** IRITZ Enora
**Groupe :** RS1

---

## Exercice 1 — Cluster

1. Combien de nœuds affiche `kubectl get nodes` ? Quel est le rôle de chacun ?
   > 3 nœuds. `k3d-lab-server-0` est le control-plane (API server, scheduler, contrôleurs) : il pilote le cluster. `k3d-lab-agent-0` et `k3d-lab-agent-1` sont les workers : ils exécutent les pods.
2. Que montre `docker ps` ? Qu'est-ce qu'un « nœud » dans k3d, concrètement ?
   > `docker ps` montre 4 conteneurs : les 3 nœuds (image `rancher/k3s`) et `k3d-lab-serverlb` (image `k3d-proxy`), le load balancer qui relie le port 8081 au port 80 du cluster. Dans k3d, un nœud est simplement un conteneur Docker qui fait tourner k3s.

## Exercice 2 — Premier déploiement

3. Quels objets Kubernetes ont été créés par `kubectl create deployment` ? (indice : `kubectl get all`)
   > Un Deployment (`web`), qui a créé un ReplicaSet (`web-68d995574f`), qui a créé un Pod (`web-68d995574f-gx98n`). Le Service `web` a été créé par `kubectl expose`, pas par `create deployment`.
4. Vous avez supprimé le pod `web-...` : que s'est-il passé, et pourquoi ?
   > L'ancien pod (`web-68d995574f-gx98n`) est passé en Terminating et un nouveau pod (`web-68d995574f-9gcsm`) a été créé immédiatement, avec un nom différent. Le ReplicaSet demande 1 réplica : Kubernetes compare en permanence l'état réel à l'état souhaité et recrée le pod manquant (boucle de réconciliation).

## Exercice 3 — Modifier un conteneur en direct

5. Après suppression du pod, votre message « Bienvenue... » a-t-il survécu ? Pourquoi ?
   > Non. La modification était faite dans le système de fichiers éphémère du conteneur. Le nouveau pod repart de l'image `nginx` d'origine, donc la page par défaut « Welcome to nginx! » est revenue. Pour garder du contenu, il faut le stocker hors du conteneur (ConfigMap, volume).
6. Pourquoi le `port-forward` a-t-il cessé de fonctionner après la suppression du pod ?
   > `kubectl port-forward svc/web` choisit un pod précis au lancement et ouvre un tunnel vers lui. Quand ce pod a été supprimé, son réseau a été fermé : `/tmp/web.log` affiche `network namespace for sandbox ... is closed` puis `error: lost connection to pod`. Le tunnel ne bascule pas sur le nouveau pod, il faut le relancer.

## Exercice 4 — Déclaratif

7. Quelle différence entre `kubectl create` et `kubectl apply` ?
   > `kubectl create` est impératif : il crée l'objet et échoue (`AlreadyExists`) s'il existe déjà. `kubectl apply` est déclaratif : il crée l'objet ou le met à jour pour qu'il corresponde au fichier YAML. On peut le relancer autant de fois qu'on veut (idempotent), c'est l'approche utilisée en production.
8. À quoi sert le `selector` d'un Service ? Que se passe-t-il s'il ne correspond à aucun pod ?
   > Le `selector` (ici `app: site`) désigne, par leurs labels, les pods qui reçoivent le trafic du Service : ce sont ses endpoints (`kubectl get endpoints site` → `10.42.1.6:80`). S'il ne correspond à aucun pod, le Service n'a aucun endpoint et les requêtes échouent.

## Exercice 5 — Scaling & mises à jour

9. Sur quels nœuds se trouvent vos 3 réplicas ? Collez la sortie de `kubectl get pods -l app=site -o wide`.
```
   NAME                    READY   STATUS    RESTARTS   AGE   IP          NODE               NOMINATED NODE   READINESS GATES
   site-6c59c4fffb-4zgrc   1/1     Running   0          7s    10.42.2.8   k3d-lab-agent-1    <none>           <none>
   site-6c59c4fffb-9nfbk   1/1     Running   0          7s    10.42.0.6   k3d-lab-server-0   <none>           <none>
   site-6c59c4fffb-d8c54   1/1     Running   0          93s   10.42.1.6   k3d-lab-agent-0    <none>           <none>
```
   > Le scheduler a réparti les 3 réplicas sur les 3 nœuds (un par nœud). Avec k3s, le nœud server-0 accepte aussi des pods.
10. Avec l'image `nginx:9.99`, quel statut avait le pod ? Quelle commande vous a donné la cause ?
    > Le nouveau pod (`site-6b7f9c66dc-jm55m`) est resté en `0/1` avec le statut `ErrImagePull` puis `ImagePullBackOff`. La commande `kubectl describe pod -l app=site` donne la cause dans les Events : l'image `nginx:9.99` ne peut pas être téléchargée car ce tag n'existe pas.
11. Pendant la panne, le site restait-il accessible ? Pourquoi ?
    > Oui. Le rolling update ne supprime un ancien pod que lorsqu'un nouveau est prêt (Ready). Le pod `9.99` ne l'étant jamais, les 3 pods `nginx:1.28` sont restés Running et le Service a continué à leur envoyer le trafic. Le déploiement est resté bloqué jusqu'au `kubectl rollout undo deploy/site`.

## Exercice 6 — Portainer & Mario

12. URL publique de votre Mario :
    > https://silver-space-engine-5gg49jq966j5fv7g-8585.app.github.dev/
13. Retrouvez le Deployment `mario` en ligne de commande. Portainer et `kubectl` parlent-ils au même composant ? Lequel ?
    > Oui. Le Deployment `mario`, créé depuis Portainer, est visible avec `kubectl get deploy mario -o yaml`, comme ceux créés en ligne de commande. Portainer et `kubectl` sont deux clients du même composant : le kube-apiserver, sur le control-plane `k3d-lab-server-0` (Portainer l'affiche comme URL de l'environnement : `kubernetes.default.svc`).

## Bonus (facultatif)

14. Bonus réalisés et remarques :
    > **A — Ingress** : l'Ingress Traefik expose le site sur le port 8081. Après suppression des 3 pods, « Bad Gateway » pendant quelques secondes (aucun pod prêt), puis le site revient tout seul sans relancer de tunnel, car l'Ingress passe par le Service.
    > **B — Probes et ressources** : ajout d'une readinessProbe HTTP sur `/` (port 80) et de requests (50m CPU / 32Mi) et limits (100m CPU / 64Mi). Les nouveaux pods restent `0/1` tant que la probe n'a pas réussi. Avec `/nope`, nginx répondrait 404 : les pods ne seraient jamais Ready et ne recevraient aucun trafic.
    > **C — Maintenance** : `drain` a marqué agent-0 comme non planifiable et évacué ses pods (site, mario, traefik, coredns), recréés sur les autres nœuds. Seul le pod du DaemonSet svclb-traefik reste. Après `uncordon`, les pods ne reviennent pas : Kubernetes ne déplace pas des pods qui fonctionnent. En revanche, les nouveaux pods (ceux de `prod`) ont bien été placés sur agent-0.
    > **D — Namespaces** : création du namespace `prod` et `kubectl apply -n prod -f k8s/site/`. Les objets portent les mêmes noms (`site`, `site-html`) que dans `default` mais sont isolés ; Portainer n'affiche que les applications du namespace sélectionné.

---

**Score obtenu avec `./scripts/check.sh` :** 18 / 18
