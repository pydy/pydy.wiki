- Extract sympy.physics.mechanics stuff to pydy
    - Would lose the fact that the test code is run for every commit of sympy

# EOMMethod

- Move the Langrangian internal to LagrangesMethod and make the API match KanesMethod more closely.
- `KanesMethod.kanes_equations()` and `LangrangesMethod.form_lagranges_equation()` don't match, it'd be nice to have same semantics.
- Make the methods run in one call instead of an init and a equations formation
- Make spatial vector object to featherstone's method

# ReferenceFrame

- `ReferenceFrame.ang_vel_in()` doesn't match the api of `Point.vel()`
- CoordinateSystem object that contains information about orientation and position? (Combination of referenceframe with an origin point)
    - Looks like some work in this direction was done in [PR #9458](https://github.com/sympy/sympy/pull/9458)
        - Could finish this PR or create a new one and close this PR

# Body

- Provide a body frame for body objects that are not attached to joints, center of mass or anything else (Sherm said this is useful for design studies). Could leave it centered on the center of mass if a location for center of mass is not provided.

# Vectors

- Make vectors immutable

# System

- It is annoying that the constants_symbols (and similar attributes) are stored as sets.