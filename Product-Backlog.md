- Extract sympy.physics.mechanics stuff to pydy

# EOMMethod

- Move the Langrangian internal to LagrangesMethod and make the API match KanesMethod more closely.
- `KanesMethod.kanes_equations()` and `LangrangesMethod.form_kanes_equation()` don't match, it'd be nice to have same semantics.
- Make the methods run in one call instead of an init and a equations formation
- Make spatial vector object to featherstone's method

# ReferenceFrame

- `ReferenceFrame.ang_vel_in()` doesn't match the api of `Point.vel()`

# Vectors

- Make vectors immutable

# System

- It is annoying that the constants_symbols (and similar attributes) are stored as sets.