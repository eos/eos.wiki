# Meeting 2021-03-16

## Agenda

 1. **CI builds**

    As discussed with Tom, it might be useful to provide the binary builds of EOS
    via PyPI. Non-building users like Romy and Keri would benefit from not having to wait for
    a release.
    Open questions:
    - Do not want to replace existing versioned releases!

      -> different package name? ``eoshep-latest``?

    - Cannot use the default PyPI server, since it only permits one package file per version.

      Solution? Philip has some experience with the Python ecosphere: Is there a standard for CI or nightly builds?
    
 2. [**Issue 171**](https://github.com/eos/eos/issues/171) -- **rename ``hbar`` and ``G_Fermi``**

    Presently, ``Constraints`` and ``Observables`` use the class ``QualifiedName`` for their
    respective registries. Issue 171 includes the changes needed to switch ``Parameters`` to the
    same interface.

    Benefits:
    - We would enable users to search for process-specific parameters, e.g., for a specific name
      prefix rather than the full name.

    Drawbacks:
    - Will likely cause conflicts for a large number of developers who are ill-prepared to
      deal with it (K. Dugic, E. Eberhard)

 3. **Python user interface** / **User experience**

    Presently, the users need to create their own analysis or plot descriptions from scratch.
    Should we add helper functions that provide some default ones?

    Possible starting points:
    - ``eos.plot.plot_observable(name, variable, args_only=False)`` ?
      Returns the plot in the Jupyter interface, or its arguments if ``args_only=True``.

 4. **Miscellaneous**

    ??