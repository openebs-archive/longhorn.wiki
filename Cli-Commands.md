### Remove a replica from the controller
```
docker exec -it <Controller's Container ID> longhorn rm-replica tcp://<Replica IP>:9502
```
### Add a replica to the controller
```
docker exec -it <Controller's Container ID> longhorn add-replica tcp://<Replica IP>:9502
```