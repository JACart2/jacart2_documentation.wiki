This project follows the ROS2 Python coding standards:

<https://docs.ros.org/en/rolling/The-ROS2-Project/Contributing/Code-Style-Language-Versions.html#python>

Tooling:
* Linters: 
    * [`ruff`](https://github.com/astral-sh/ruff)
    * [`pydoclint`](https://github.com/jsh9/pydoclint) `--style=sphinx`
* Formatter: `ruff format` with `quote-style = "single"`
    * (ROS2 style requires single quote strings)
* Type hints?: Yes!
    * Justification: Used within rclpy.  Static type checking is good.
* Docstring style: sphinx
    * <https://sphinx-rtd-tutorial.readthedocs.io/en/latest/docstrings.html>
    * Justification: Used by rclpy.

