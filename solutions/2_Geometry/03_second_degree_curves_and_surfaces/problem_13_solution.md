### Exercise 13. Intersection of a Sphere and a Plane

Given the sphere

$$
x^2+y^2+z^2=25
$$

and the plane $z=3$, find the equation of the intersection curve and its radius. Then describe what happens for $z=c$ depending on $c$.

#### Solution

1. **Intersection with the plane $z=3$:**
   - Substituting $z=3$ into the sphere equation $x^2+y^2+z^2=25$ gives

$$
x^2+y^2+3^2 = 25,
$$

   - which simplifies to

$$
x^2+y^2 = 16.
$$

   - Thus, the intersection curve in the plane $z=3$ is a circle centered at $(0,0,3)$ with radius

$$
r = \sqrt{16} = 4.
$$

2. **General intersection with the plane $z=c$:**
   - Substituting $z=c$ into $x^2+y^2+z^2=25$ yields

$$
x^2+y^2 = 25 - c^2.
$$

   - Depending on the value of $c$, three cases occur:
     - **$|c| < 5$ (i.e., $-5 < c < 5$):** Here $25-c^2 > 0$, so the plane intersects the sphere in a circle centered at $(0,0,c)$ of radius $r(c)=\sqrt{25-c^2}$. The radius reaches its maximum $r(0)=5$ at the equator $c=0$ and decreases monotonically as $|c|$ approaches $5$.
     - **$|c| = 5$ (i.e., $c=5$ or $c=-5$):** Here $25-c^2 = 0$, giving $x^2+y^2=0$. The plane is tangent to the sphere, and the intersection degenerates to a single point: the north pole $(0,0,5)$ for $c=5$ and the south pole $(0,0,-5)$ for $c=-5$.
     - **$|c| > 5$ (i.e., $c < -5$ or $c > 5$):** Here $25-c^2 < 0$. Because $x^2+y^2 \ge 0$ for all real $x,y$, there are no real solutions and the plane does not intersect the sphere (empty intersection).
