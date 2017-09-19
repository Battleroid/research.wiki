`db.connect` -> `db.get_conn` to work

### sample output

```

g1 (shape=215, q=-0.00382):
|-g1,1 (shape=58, q=0.03233) is leaf
|-X-g1,1,1 (shape=47, q=-0.05562) not saved due to: Q exceeds threshold
|-X-g1,1,2 (shape=11, q=0.06650) not saved due to g1,1,1
|-g1,2 (shape=157, q=0.08937):
|-|-g1,2,1 (shape=13, q=0.01545) is leaf
|-|-X-g1,2,1,1 (shape=4, q=-0.12264) not saved due to: Shape exceeds threshold, Q exceeds threshold
|-|-X-g1,2,1,2 (shape=9, q=-0.03793) not saved due to: Q exceeds threshold
|-|-g1,2,2 (shape=144, q=0.10751):
|-|-|-g1,2,2,1 (shape=12, q=0.00362) is leaf
|-|-|-X-g1,2,2,1,1 (shape=3, q=-0.16148) not saved due to: Shape exceeds threshold, Q exceeds threshold
|-|-|-X-g1,2,2,1,2 (shape=9, q=-0.13430) not saved due to: Q exceeds threshold
|-|-|-g1,2,2,2 (shape=132, q=0.11313):
|-|-|-|-g1,2,2,2,1 (shape=13, q=0.04546) is leaf
|-|-|-|-X-g1,2,2,2,1,1 (shape=1, q=-0.12057) not saved due to: Shape exceeds threshold, Q exceeds threshold
|-|-|-|-X-g1,2,2,2,1,2 (shape=12, q=0.04330) not saved due to g1,2,2,2,1,1
|-|-|-|-g1,2,2,2,2 (shape=119, q=0.10734) is leaf
|-|-|-|-X-g1,2,2,2,2,1 (shape=9, q=-0.01805) not saved due to: Q exceeds threshold
|-|-|-|-X-g1,2,2,2,2,2 (shape=110, q=0.11841) not saved due to g1,2,2,2,2,1

g2 (shape=161, q=-0.00382):
|-g2,1 (shape=18, q=0.06426) is leaf
|-X-g2,1,1 (shape=1, q=-0.04215) not saved due to: Shape exceeds threshold, Q exceeds threshold
|-X-g2,1,2 (shape=17, q=0.02050) not saved due to g2,1,1
|-g2,2 (shape=143, q=0.10486) is leaf
|-X-g2,2,1 (shape=142, q=0.11765) not saved due to g2,2,2
|-X-g2,2,2 (shape=1, q=0.00000) not saved due to: Shape exceeds threshold, Q exceeds threshold
```