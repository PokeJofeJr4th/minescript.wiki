Minescript's fixed-point calculations can be tricky, since they need to interface with regular variables. Because of this, they need to be used differently in different situations.

### Operating with Literals or Integers

When adding, subtracting, or assigning literals or integers, use `.+=`, `.-=`, and `.=`, respectively.

```
fixed_point .+= 1
fixed_point .-= 1.1
fixed_point .+= my_integer
fixed_point .= 0.01
fixed_point .= my_integer
```

When multiplying or dividing literals or integers, use `*=` and `/=`.

```
fixed_point *= 2.4
fixed_point /= 3
fixed_point *= my_integer
```

### Operating with Other Fixed-Point Values

When adding, subtracting, or assigning fixed-point values, use `+=`, `-=`, and `=`.

```
fixed_point += anther_fixed_point
fixed_point = yet_another_fixed_point
```

When multiplying or dividing fixed-point values, use `.*=` and `./=`.

```
fixed_point .*= anther_fixed_point
```

### Configuration

When running minescript, you can use the `-f` or `--fixed-point-accuracy` flags to change how precisely Minescript stores these values internally. It's recommended to keep this high for precision, but it can be lowered if you run into overflow errors. The default value is 1000.
