Occasionally while building a package you may see a message stating

    Relocations in generic ELF (EM: 3)

Unfortunately this means that this package cannot be cross compiled, including using distcc. Please reattempt building the package with `FEATURES="-distcc" emerge <package>`