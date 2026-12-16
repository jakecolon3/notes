Scacchiera $n\times n$, dire se esiste un cammino da $i_1,j_1$ a $i_2,j_2$ per un cavallo e stabilire il minimo numero di mosse in $O(n^2)$.
```python
def knight(s: Scacchiera, i1, j1, i2, j2):
    g = grafo con vertici per ogni cella
    for (i,j) in g:
        adj[ij] = [ (x,y) for (x,y) in [
            (i+1,j+2), (i-1,j+2), (i-1,j-2), (i+1,j-2),
            (i+2,j+1), (i-2,j+1), (i-2,j-1), (i+2,j-1),
        ] if 0 <= x < n and 0 <= y < n ]
    dist = BFS(g, (i1, j1))
    return dist[i2][j2]
```

Rientra nella complessità dato che il BFS ha complessità $O(nm)$ con $m$ in questo caso $\leq 8n^2$, dato che abbiamo $n^2$ nodi ed ogni nodo ha al massimo 8 archi.

---

Sia $G$ un grafo diretto con pesi $p: V(G)\cup E(G)\to \mathbb{R}^+$. Il peso totale di un ciclo $C$ è: $\sum_{v\in V(C)}p(v)+\sum_{e\in E(C)}p(e)$. Trovare in tempo $O(n(n+m)\log n$ il peso minimo di un ciclo.

- Sposta pesi dai nodi agli archi entranti
- Fai Dijkstra su ogni nodo
- Controlla i nodi $u$ adiacenti e con arco entrante ad ogni nodo $v$
    Somma la distanza tra $u$ e $v$ con l'arco $uv$
- Prendi il minimo
```python
def min_ciclo(g: Grafo, p: Pesi):
    for uv in archi(g):
        w(u, v) = p(u, v) + p(v)
    min = -1
    dist = []
    for v in g:
        dist = dijkstra(g, w, v)
        for uv in archi_entranti(v):
            if dist[u] + w(u,v) < min:
                min = dist[u] + w(u,v)
    return min
```

---

Dato $A$ un array, una sottosequenza è crescente se consiste di indici $i_1 < i_2 < ... < i_k$ con $A[i_1] < A[i_2] < ... < A[i_k]$. Trovare in $O(n^2)$ la lunghezza massima di una sottosequenza crescente.

Programmazione dinamica: possiamo creare un array dove $m[i]=$ sottosequenza max che termina con $A[i]$.
```python
def sottoseq_crescente(a):
    n = len(a)
    m = [0] * n
    m[0] = 1
    for i in range(1, n):
        temp = 1
        for j in range(1, i-1)
            if a[j] < a[i] and m[j] + 1 > temp: # se a[j] < a[i] significa che possiamo estendere la sequenza con a[i]
                temp = m[j] + 1
        m[i] = temp
    return max(m)
```

---

Sia $A$ un array di interi. Un'inversione in $A$ è una coppia $i,j$ con $i<j$ e $A[i]>A[j]$. Contare il numero di inversioni in tempo $O(n\log^2n)$

```python
def inversioni(a):
    if len(a) == 1: return 0
    if len(a) == 2:
        return 1 if a[0] > a[1] else 0
    m = n/2
    left  = inversioni(a[m:])
    right = inversioni(a[:m])
    between = 0
    sort = sorted(a[:m]) # nlog(n)
    for x in a[m:]:
        i = find_primo_minore_di(x, sort) # log(n)
        between += len(sort[i:]) if i is not None else 0
    return left + between + right
```

---

Sia $G$ un grafo diretto fortemente connesso. Dimostrare che per qualsiasi arco $u,v$ esiste un $z$ t.c. $\exists$ un DFS che parte da $z$ con $u,v$ un arco all'indietro. Dire se ciò vale anche se $G$ non è fortemente connesso.

Fissando $z = v$, un qualsiasi DFS da $z$ raggiunge $u$ dato che $G$ è fortemente connesso. $u,v$ è un arco all'indietro per quel DFS dato che $u$ è un antenato di $v$ ($v$). Questo non vale se il grafo non è fortemente connesso dato che non è detto che esiste un DFS che raggiunge $u$.
