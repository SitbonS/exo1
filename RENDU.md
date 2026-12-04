# Rendu — Atelier Kubernetes

> Complétez ce fichier au fil de l'atelier, puis faites un commit et un push (voir la section « Rendu » du README).

**Nom / Prénom :** SAMUEL SITBON
**Groupe :** RS3

---

## Exercice 1 — Cluster

1. Combien de nœuds affiche `kubectl get nodes` ? Quel est le rôle de chacun ?
   >Le cluster comporte trois nœuds : k3d-lab-server-0, qui assure la gestion et l'orchestration du cluster (Control Plane), et deux Workers, k3d-lab-agent-0 et k3d-lab-agent-1, qui exécutent les applications. Les trois nœuds sont en état Ready.
2. Que montre `docker ps` ? Qu'est-ce qu'un « nœud » dans k3d, concrètement ?
   >La commande affiche les conteneurs Docker en cours d'exécution. Chaque nœud k3d correspond à un conteneur Docker exécutant k3s. Un quatrième conteneur, k3d-lab-serverlb, assure le rôle de load balancer.

## Exercice 2 — Premier déploiement

3. Quels objets Kubernetes ont été créés par `kubectl create deployment` ? (indice : `kubectl get all`)
   >Un Deployment web a été créé, entraînant automatiquement la création d'un ReplicaSet et d'un Pod. Le Service web a ensuite été créé séparément avec kubectl expose.
4. Vous avez supprimé le pod `web-...` : que s'est-il passé, et pourquoi ?
   >Le pod web-68d995574f-9x7nq a été remplacé par web-68d995574f-nwqwb. Le ReplicaSet recrée automatiquement un pod afin de maintenir le nombre de réplicas demandé.

## Exercice 3 — Modifier un conteneur en direct

5. Après suppression du pod, votre message « Bienvenue... » a-t-il survécu ? Pourquoi ?
   >Non. La modification effectuée directement dans le conteneur n'est pas persistante. Le nouveau pod est créé à partir de l'image Nginx d'origine.
6. Pourquoi le `port-forward` a-t-il cessé de fonctionner après la suppression du pod ?
   >Le tunnel est associé à un pod précis, même lorsqu'il est ouvert vers un Service. La suppression de ce pod interrompt la connexion. Il faut relancer le tunnel vers un pod disponible.

## Exercice 4 — Déclaratif

7. Quelle différence entre `kubectl create` et `kubectl apply` ?
   >kubectl create crée une nouvelle ressource. kubectl apply permet de créer ou de mettre à jour une ressource à partir d'une configuration déclarative, généralement un fichier YAML.
8. À quoi sert le `selector` d'un Service ? Que se passe-t-il s'il ne correspond à aucun pod ?
   >Le selector identifie les pods ciblés par le Service à partir de leurs labels. Si aucun pod ne correspond, le Service ne dispose d'aucune destination vers laquelle transmettre le trafic.

## Exercice 5 — Scaling & mises à jour

9. Sur quels nœuds se trouvent vos 3 réplicas ? Collez la sortie de `kubectl get pods -l app=site -o wide`.
   ```NAME                    READY   STATUS    RESTARTS   AGE   IP          NODE               NOMINATED NODE   READINESS GATES
site-7f6cb88fdf-2dg45   1/1     Running   0          8s    10.42.2.5   k3d-lab-server-0   <none>           <none>
site-7f6cb88fdf-dmklr   1/1     Running   0          76s   10.42.0.7   k3d-lab-agent-0    <none>           <none>
site-7f6cb88fdf-rjdxb   1/1     Running   0          8s    10.42.1.8   k3d-lab-agent-1    <none>           <none>

   ```
10. Avec l'image `nginx:9.99`, quel statut avait le pod ? Quelle commande vous a donné la cause ?
    >Le pod site-595bd6c594-pfsqp présentait les statuts ErrImagePull et ImagePullBackOff. La commande kubectl get events --sort-by=.lastTimestamp a montré que l'image nginx:9.99 était introuvable sur Docker Hub (NotFound).
11. Pendant la panne, le site restait-il accessible ? Pourquoi ?
    >Oui. Le mécanisme de Rolling Update conserve les anciens pods opérationnels tant que les nouveaux ne sont pas prêts. Les pods utilisant Nginx 1.28 continuent donc à assurer le service.

## Exercice 6 — Portainer & Mario

12. URL publique de votre Mario :
    >https://laughing-bassoon-q77994wj7g5xfvgr-8585.app.github.dev/
13. Retrouvez le Deployment `mario` en ligne de commande. Portainer et `kubectl` parlent-ils au même composant ? Lequel ?
    >La commande kubectl get deploy mario -o yaml permet de consulter le Deployment. Portainer et kubectl communiquent tous les deux avec le Kubernetes API Server. Ils permettent de gérer les mêmes ressources, depuis une interface graphique ou en ligne de commande.

## Bonus (facultatif)

14. Bonus réalisés et remarques :
    >

---

**Score obtenu avec `./scripts/check.sh` :** ... / ...
