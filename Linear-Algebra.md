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

normalize() returns the unit vector in the same direction as its argument:

    from Utilities.LinearAlgebra import vec3, norm, normalize
    v = vec3(5, 12, 0)
    print(norm(v))
    # 13

    w = normalize(v)
    print(w[0], w[1], w[2])
    # 0.384615, 0.923077, 0.0

    print(norm(w))
    # 1.0



Convert Euler angles to a car's orientation matrix:
    
    from Utilities.LinearAlgebra import vec3, mat3, euler_rotation

    # get pitch, yaw, roll from gametick packet (in radians)
    orientation = euler_rotation(vec3(pitch, yaw, roll))

Using the orientation matrix to find the world coordinates of a location
given in terms of how it is in front, to the left, and above:

    offset_local = vec3(
      150.0, # how far in front of the car
      60.0,  # how far to the left of the car
      300.0  # how far above the car
    )

    world_pos = car_pos + dot(orientation, offset_local)

Using the orientation matrix to find the local coordinates of a world location

    offset_local = dot(world_pos - car_pos, orientation)

    # world_pos is offset_local[0] units in front of the car
    # world_pos is offset_local[1] units to the left of the car
    # world_pos is offset_local[2] units above of the car