The following gives an overview of how you can link to various targets in Sphinx.

Links inside tudat-space
========================

Link to label inside ``tudat-space``:
```rst
:ref:`getting_started_quickstart`
```

where the label is defined as
```rst
.. _getting_started_quickstart:
```

will be rendered as [Quickstart: Tudat(Py) in 10 minutes](https://docs.tudat.space/en/latest/_src_getting_started/quickstart.html#getting-started-quickstart)


Link to file inside ``tudat-space``:

```rst
:ref:`/_src_getting_started/quickstart.rst`
```
will be rendered as [Quickstart: Tudat(Py) in 10 minutes](https://docs.tudat.space/en/latest/_src_getting_started/quickstart.html#getting-started-quickstart)

This is not preferred, as the file path may change.
However, if you want to link to a file, use absolute paths (relative to the `conf.py` file, with a prepended `/` such that the link does not break if you move the file where the link is placed).


Custom link text:
```rst 
:ref:`Slowstart in 30 minutes <getting_started_quickstart>`
```

will be rendered as [Slowstart in 30 minutes](https://docs.tudat.space/en/latest/_src_getting_started/quickstart.html#getting-started-quickstart).

Links to API reference
==========================
For all module-level references, use the `:doc:` directive:

Link to top level API documentation
------------------------------------

```rst
:doc:`index` 
```
will be rendered as [API Reference](https://py.api.tudat.space/en/latest/index.html).

Link to module
------------------------------------

```rst
:doc:`astro`
```

will be rendered as [astro](https://py.api.tudat.space/en/latest/astro.html).

Link to submodule
------------------------------------

```rst
:doc:`astro/element_conversion`
```

will be rendered as [element_conversion](https://py.api.tudat.space/en/latest/astro/element_conversion.html)

Link to class
------------------------------------

```rst
:class:`tudatpy.numerical_simulation.propagation_setup.propagator.TranslationalStatePropagatorSettings`
```

will be rendered as [`tudatpy.numerical_simulation.propagation_setup.propagator.TranslationalStatePropagatorSettings`](https://py.api.tudat.space/en/latest/propagator.html#tudatpy.numerical_simulation.propagation_setup.propagator.TranslationalStatePropagatorSettings).

Shortening links
------------------------------------

Links can be shortened to last part of the link by using the ``~`` symbol: 

```rst
:class:`~tudatpy.numerical_simulation.propagation_setup.propagator.TranslationalStatePropagatorSettings`
```

will be rendered as [`TranslationalStatePropagatorSettings`](https://py.api.tudat.space/en/latest/propagator.html#tudatpy.numerical_simulation.propagation_setup.propagator.TranslationalStatePropagatorSettings).

Link to attribute
------------------------------------

```rst
:attr:`~tudatpy.numerical_simulation.propagation_setup.propagator.TranslationalStatePropagatorSettings.acceleration_settings`
```

will be rendered as [`acceleration_settings`](https://py.api.tudat.space/en/latest/propagator.html#tudatpy.numerical_simulation.propagation_setup.propagator.TranslationalStatePropagatorSettings.acceleration_settings).

Link to property
------------------------------------

```rst
:attr:`~tudatpy.numerical_simulation.propagation_setup.propagator.MultiTypePropagatorSettings.propagator_settings_per_type`
```

will be rendered as [`propagator_settings_per_type`](https://py.api.tudat.space/en/latest/propagator.html#tudatpy.numerical_simulation.propagation_setup.propagator.MultiTypePropagatorSettings.propagator_settings_per_type).

Link to method
------------------------------------

```rst
:meth:`~tudatpy.numerical_simulation.propagation_setup.propagator.TranslationalStatePropagatorSettings.get_propagated_state_size()`
```

will be rendered as [`get_propagated_state_size()`](https://py.api.tudat.space/en/latest/propagator.html#tudatpy.numerical_simulation.propagation_setup.propagator.TranslationalStatePropagatorSettings.get_propagated_state_size)

Link to function
------------------------------------

```rst
:func:`~tudatpy.numerical_simulation.propagation_setup.propagator.translational()`
```

will be rendered as [`translational()`](https://py.api.tudat.space/en/latest/propagator.html#tudatpy.numerical_simulation.propagation_setup.propagator.translational)

Link to enumeration
------------------------------------

```rst
:class:`~tudatpy.numerical_simulation.propagation_setup.propagator.TranslationalPropagatorType`
```

will be rendered as [`TranslationalPropagatorType`](https://py.api.tudat.space/en/latest/propagator.html#tudatpy.numerical_simulation.propagation_setup.propagator.TranslationalPropagatorType)