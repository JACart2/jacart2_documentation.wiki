This project follows the ROS2 Python coding standards:

<https://docs.ros.org/en/rolling/The-ROS2-Project/Contributing/Code-Style-Language-Versions.html#python>

Tooling:
* Formatter: `black --skip-string-normalization`
    * Reasoning: black is mature and takes all formatting decisions out of our hands.
    * (ROS2 style requires single quote strings, black prefers double quotes)
* Type hints?: Yes!
    * Used within rclpy.  Static type checking is good.
* Docstring style: sphinx
    * <https://sphinx-rtd-tutorial.readthedocs.io/en/latest/docstrings.html>
    * Used by rclpy

