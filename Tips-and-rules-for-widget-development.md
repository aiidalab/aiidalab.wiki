# Tips and rules for widget development

AiiDAlab uses [Jupyter widgets (`ipywidgets`)](https://ipywidgets.readthedocs.io/en/latest/) to build interactive graphical user interfaces (GUIs). Widgets provide a convenient way to combine Python logic with browser-based controls and visualizations. AiiDAlab also provides reusable widgets integrated with AiiDA for common scientific workflows.

This guide introduces the available widgets, explains how to build your own, and describes practices for managing background work, database access, and widget lifecycles safely.

## Use existing widgets when possible

AiiDAlab apps commonly need to:

- Prepare calculation inputs, such as atomic structures.
- Select computational resources and submit calculations through AiiDA.
- Monitor running calculations.
- Find, visualize, and analyze calculation results.

The [`aiidalab-widgets-base` library](https://aiidalab-widgets-base.readthedocs.io/) provides reusable widgets for these tasks and is preinstalled in the AiiDAlab environment. Refer to its documentation for individual widgets and their APIs.

![Demonstration of AiiDAlab widgets](https://github.com/aiidalab/aiidalab/blob/main/docs/source/app_development/include/aiidalab-widgets-base.gif)

Other useful widget libraries include:

- [ipywidgets](https://ipywidgets.readthedocs.io/): General-purpose controls such as text inputs, sliders, buttons, progress bars, and dropdowns.
- [widget-periodictable](https://github.com/osscar-org/widget-periodictable): Interactive periodic table for selecting elements.
- [widget-bandsplot](https://github.com/osscar-org/widget-bandsplot): Interactive plots of electronic band structures and densities of states.
- [widget-jsmol](https://github.com/osscar-org/widget-jsmol): JSmol molecular visualization in Jupyter notebooks.

## Understand widgets and traitlets

A widget is a Python object connected to a browser-side representation. Its state is exposed through attributes called *traits*, implemented using [traitlets](https://traitlets.readthedocs.io/). Python code can read these traits and observe changes, allowing the interface to react to user input.

For example, run the following in a Jupyter notebook:

```python
from ipywidgets import FloatSlider

slider = FloatSlider(
    value=273.0,
    min=100.0,
    max=500.0,
    description="Temperature [K]",
)


def slider_change(change):
    """React to changes in the slider value."""
    if change["new"] > 373.0:
        print("Boiling now!")


slider.observe(slider_change, names="value")

# The current value is available as slider.value.
slider
```

Observers can remain registered and continue generating updates for as long as their widget and kernel remain alive. When an observer is no longer needed, unregister it with `slider.unobserve(slider_change, names="value")`.

## Build reusable widgets

Widgets have two sides:

- **Python:** Defines the widget's API, state, and interactions with Python code.
- **JavaScript or TypeScript:** Renders the interface in the browser and synchronizes changes with the Jupyter kernel.

When composing existing widgets into a reusable interface, you can generally work entirely in Python. Many widgets in [`aiidalab-widgets-base`](https://github.com/aiidalab/aiidalab-widgets-base) follow this pattern.

To create a new visualization or customize browser-side behavior beyond what existing widgets support, you may need to implement a JavaScript or TypeScript component. See the [ipywidgets custom widget tutorial](https://ipywidgets.readthedocs.io/en/stable/examples/Widget%20Custom.html) and the libraries listed above for examples.

## Create custom widgets with AnyWidget

For widgets that require custom JavaScript or TypeScript, consider using [AnyWidget](https://anywidget.dev/). AnyWidget simplifies the development of custom Jupyter widgets by eliminating much of the configuration and boilerplate traditionally required to build and distribute them.

AnyWidget builds on the existing Jupyter widgets ecosystem and supports traitlets for synchronizing state between Python and the frontend. It offers several advantages:

- **Simpler development:** Create custom widgets without configuring a dedicated JupyterLab extension or complex build system.
- **Modern frontend technologies:** Use JavaScript, TypeScript, or frameworks such as React for sophisticated interactive components.
- **Hot module reloading:** Update frontend code during development without restarting the kernel.
- **Easy distribution:** Package and distribute widgets as ordinary Python packages.
- **Broad compatibility:** Use widgets across supported environments, including JupyterLab, Jupyter Notebook, and VS Code.

### A simple example

An AnyWidget consists of a Python class defining its state and a JavaScript module defining its appearance and behavior.

```python
import anywidget
import traitlets


class CounterWidget(anywidget.AnyWidget):
    _esm = """
    function render({ model, el }) {
        const button = document.createElement("button");

        const update = () => {
            button.textContent = `Count: ${model.get("count")}`;
        };

        button.addEventListener("click", () => {
            model.set("count", model.get("count") + 1);
            model.save_changes();
        });

        model.on("change:count", update);
        update();
        el.appendChild(button);

        return () => {
            model.off("change:count", update);
        };
    }

    export default { render };
    """

    count = traitlets.Int(0).tag(sync=True)


CounterWidget()
```

The `count` trait is synchronized between Python and JavaScript. Changes made in either environment are reflected in the other.

For larger widgets, frontend code should be maintained in separate files rather than embedded in Python strings. AnyWidget supports referencing JavaScript and CSS files directly, making it straightforward to organize and maintain custom components.

### Organizing and packaging larger widgets

For simple widgets, embedding JavaScript directly in the Python class is convenient. However, as a widget grows in complexity, we recommend separating its Python, JavaScript, and CSS code into dedicated files.

AnyWidget supports loading frontend assets from external files, making it easy to organize a widget as a small Python package.

For example:

```text
my-widget/
├── pyproject.toml
└── src/
    └── my_widget/
        ├── __init__.py
        ├── widget.py
        └── static/
            ├── widget.js
            └── widget.css
```

The Python widget class can then reference these files:

```python
from pathlib import Path

import anywidget
import traitlets


HERE = Path(__file__).parent


class MyWidget(anywidget.AnyWidget):
    _esm = HERE / "static" / "widget.js"
    _css = HERE / "static" / "widget.css"

    value = traitlets.Unicode("").tag(sync=True)
```

Make sure that the JavaScript and CSS files are included in the Python package when building distributions.

For widgets with more sophisticated frontend requirements, such as React components or TypeScript, consider maintaining a dedicated frontend source directory and build process that produces the JavaScript and CSS assets distributed with the Python package.

**We recommend developing larger, reusable widgets in their own repositories**, rather than embedding them directly in an AiiDAlab app. This offers several benefits:

- **Reusability:** Widgets can be shared across multiple AiiDAlab apps and other Jupyter-based projects.
- **Independent development:** Widgets can evolve without being tied to the development cycle of a particular app.
- **Testing and maintenance:** Each widget can have its own tests, documentation, and CI workflows.
- **Versioning and distribution:** Widgets can be released independently and installed as Python dependencies.
- **Clear separation of concerns:** Apps focus on scientific workflows and application logic, while widgets provide reusable interface components.

Not every custom widget needs its own package or repository. Small, app-specific components can remain within the app's codebase. However, once a widget becomes sufficiently complex or has potential for reuse, extracting it into a standalone package and repository is generally preferable.

### When to use AnyWidget

Use standard `ipywidgets` when composing existing controls is sufficient. Consider AnyWidget when developing a new interactive visualization, integrating a JavaScript library, or building a reusable component that requires substantial frontend functionality.

AnyWidget does not replace the need to manage widget lifecycles carefully. Event listeners, timers, and other frontend resources should be cleaned up when the widget is removed. Likewise, Python-side observers and background tasks must follow the lifecycle practices described below.

For more information, see the [AnyWidget documentation](https://anywidget.dev/).

## Respect the three lifecycles

An AiiDAlab app can involve three distinct lifecycles:

1. **Browser page:** The visible interface may close, reload, or lose its connection.
2. **Jupyter kernel:** The Python process holding widget state and executing callbacks may outlive the browser page.
3. **AiiDA process:** A workchain submitted with `aiida.engine.submit()` runs through the AiiDA daemon and does not require the notebook kernel to remain open.

Keep these boundaries in mind when designing long-running work. Submit durable calculations through AiiDA and use notebook workers only to observe their progress, fetch results, or update the interface. Closing an app should stop its observers, **not** cancel a workchain submitted to the daemon.

By contrast, `aiida.engine.run()` executes in the local Python interpreter and is not suitable for work that must survive kernel shutdown.

## Give every background task an explicit lifecycle

Before starting a background task, decide:

- What starts it, and can it be started twice accidentally?
- What causes it to finish?
- How is it stopped when the selected process changes or the widget is closed?
- Could a network request, subprocess, or queue operation block indefinitely?
- What happens if the kernel exits before it finishes?

For periodic polling and other observational work, a stop event and daemon thread offer a simple pattern:

```python
import threading


class Poller:
    def __init__(self, poll, interval=5):
        self._poll = poll
        self._interval = interval
        self._stop = threading.Event()
        self._thread = None

    def start(self):
        if self._thread is not None and self._thread.is_alive():
            return
        self._stop.clear()
        self._thread = threading.Thread(target=self._run, daemon=True)
        self._thread.start()

    def _run(self):
        while not self._stop.wait(self._interval):
            self._poll()

    def stop(self):
        self._stop.set()
        if self._thread is not None:
            self._thread.join(timeout=2)
            if not self._thread.is_alive():
                self._thread = None
```

Call `stop()` during explicit widget teardown or when changing the observed process. Waiting on the event, instead of calling `time.sleep()`, lets the poller respond promptly to stop requests even with a long polling interval.

A daemon thread is only a **shutdown backstop**: Python may terminate it abruptly when the kernel exits. Do not depend on daemon threads to complete writes, installations, exports, or other operations requiring cleanup. Give such tasks explicit completion and cancellation behavior, or execute them outside the notebook kernel.

Closing a browser tab does **not** necessarily invoke a Python widget method, so explicit teardown alone is insufficient to guarantee cleanup.

## Keep AiiDA ORM entities within their worker threads

AiiDA ORM entities are backed by database sessions. An entity loaded in one thread may not have a usable session in another thread. Avoid sharing loaded ORM entities between widget callbacks and background workers.

Instead, retain stable identifiers, such as node, computer, or code UUIDs, and user email addresses. Load an entity in the thread that needs it, perform database operations there, and return only identifiers or plain results.

```python
import threading
from queue import Queue

from aiida import orm


def get_node_label(node_uuid, labels):
    node = orm.load_node(node_uuid)
    labels.put(node.label)


labels = Queue()
worker = threading.Thread(
    target=get_node_label,
    args=(node_uuid, labels),
    daemon=True,
)
worker.start()
```

For users, load the entity in the worker with `orm.User.collection.get(email=user_email)`.

Do not cache loaded ORM entities on widgets for later use by another thread. Pass a result back to the widget through a queue or another controlled handoff instead.

## Prevent blocked threads and excessive updates

Background workers should have bounded resource usage and predictable termination:

- Avoid `while True` polling loops with `time.sleep()` and no stop condition.
- Set timeouts on network calls, subprocess waits, and queue operations. A timeout on one read may not bound an entire operation.
- Track active threads and prevent duplicate starts or accumulating `threading.Timer` instances.
- Avoid unbounded `join()` calls during shutdown; a blocked worker could prevent the kernel from exiting cleanly.
- Keep UI updates infrequent and bounded. Avoid publishing unchanged values or growing output indefinitely.
- Where appropriate, schedule widget updates on the kernel's event loop rather than modifying widget state concurrently from several worker threads.

## Clean up browser sessions and limit server memory growth

Browser disconnection and kernel shutdown are separate events. Appmode can ask the Jupyter server to remove an app's session and kernel when its page is closed. For browser-side cleanup, use the `pagehide` event rather than relying on `unload`, which browsers may skip.

Neither event is guaranteed when a browser crashes or connectivity is lost. **Server-side kernel culling is therefore essential** as a fallback.

Memory growth may occur outside the kernel itself. When `MappingKernelManager.buffer_offline_messages=True`, Jupyter buffers kernel messages if no frontend is connected. An orphaned kernel that keeps printing or updating widget traits may therefore increase **Jupyter server memory usage**, even when the kernel's own memory consumption remains stable.

Marking worker threads as daemon threads does not solve this problem while the kernel remains alive. Stop unused observers, throttle widget updates, and review the deployment's message buffering and idle-kernel culling settings. Continuous kernel activity can also interfere with idle-time culling.

## Test lifecycle behavior, not just widget functionality

Verify that apps behave correctly when the browser disconnects, a user switches processes, or background work is interrupted.

1. **Close the app after submitting a calculation.** Confirm that its notebook kernel exits while the submitted AiiDA workchain continues under the daemon.
2. **Disconnect the browser without successful page cleanup.** Inspect server sessions, frontend connections, kernel activity, and server memory over time. Confirm that the configured culler eventually removes a quiet orphaned kernel.
3. **Switch between observed processes.** Confirm that old observers stop and no duplicate polling workers remain.
4. **Start and stop observers repeatedly.** Confirm that thread counts and memory do not grow without bound.
5. **Shut down during a blocked operation.** Confirm that timeouts and cancellation paths allow prompt cleanup.

A thread having `daemon=True` is **not**, by itself, evidence that lifecycle management is correct.
