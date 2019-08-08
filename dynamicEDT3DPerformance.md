# dynamic EDT 3D performance results

## Storage of distance lookup map

| Storage method | Lookup Speed (millions/second) | RAM usage (MB) | Description |
|---|---|---|---|
| std::unordered_map<((int points) x, y, z), float> | 6.6 | 300 | Map was passed a has created by using boost::hash_combine on each point dimension |
| octree storing float | 4.7 | 220 | Full octree space was NOT filled.  Max dist points were not written into tree |
| tsl::sparse_map<int hashvalue, float> | 13.7 | 28.8 | x, y, z point dimensions are hashed into the `hashvalue` using boost::hash_combine.  Taken care of via wrapper instead of directly using point type and giving tsl the hash function.  Disadvantage is initial population time, which was still reasonable but slower than other methods listed here |
| opencv sparceMat | 4.6 | 517 | --- |
| octomap storing xyz nearest neighbor | 6.4 | 288 | --- |
| octomap storing xyz nearest neighbor* | 6.4 | 544 | This map stored points corresponding to maxdist |