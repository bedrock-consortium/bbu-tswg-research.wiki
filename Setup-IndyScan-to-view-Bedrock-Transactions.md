To get IndyScan to look at Bedrock, I had to:

Add `127.0.0.1       indyscanpool` to `/etc/hosts`

Clone repo at [https://github.com/Patrik-Stas/indyscan]()

Modify `start/docker-compose.yml`:

```
       - esnet
       - indyscan
     environment:
-      - WORKER_CONFIGS=/home/indyscan/indyscan-daemon/app-configs-docker/INDYSCANPOOL.json
+      - WORKER_CONFIGS=/home/indyscan/indyscan-daemon/app-configs-docker/BEDROCKPOOL.json
       - LOG_LEVEL=info
       - LOG_HTTP_REQUESTS=true
       - LOG_HTTP_RESPONSES=true
```

Then in `start/app-configs-daemon` I added BEDROCKPOOL.json which was copied from INDYSCANPOOL.json and where I made the following modification:

```
< "INDY_NETWORK": "INDYSCANPOOL",
 —
 > "INDY_NETWORK": "BEDROCKPOOL",
```

Then added the Bedrock genesis file (from [https://github.com/bedrock-consortium/bbu-tswg-research/blob/main/pool_transactions_genesis]()) as `start/app-configs-daemon/genesis/BEDROCKPOOL.txn`

Started the containers by doing: _docker-compose -f start/docker-compose.es.yml -f start/docker-compose.yml up -d_

Bring up web UI by visiting [https://localhost:3707]().  A list of transactions on Bedrock should be visible.