The Linear Algebra module provides the tools for doing basic matrix and vector arithmetic in 2 and 3 dimensions.

    from Utilities.LinearAlgebra import vec3
    a = vec3(0, 1, 2)
    b = vec3(3, 1, -1)
    c = a + 2.5 * b

    print(c[0], c[1], c[2]) 
    # 7.5, 3.5, -0.5

norm() returns the Euclidean length of a vector:

    from Utilities.LinearAlgebra import vec3, norm
    print(norm(vec3(3, 0, 4)))
    # 5

normalize() returns a unit vector in the same direction as its argument:

    from Utilities.LinearAlgebra import vec3, norm, normalize
    v = vec3(5, 12, 0)
    print(norm(v))
    # 13

    w = normalize(v)
    print(w[0], w[1], w[2])
    # 0.384615, 0.923077, 0.0

    print(norm(w))
    # 1.0
