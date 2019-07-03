You have to add a new method in file `/general_mng/scripts/scenario/LocalManagerWrapper.py`, take inspiration from existant methods (introduce).

```py
    def do_something_better(self, speech, timeout, animated_speech=True, speech_recognition=True):
        # Your awesome function with parameters
        ...
        status, result = self._execute_request("doSomethingBetter", payload, timeout)
        return result

```

## In HRI-Python repo
1. Create a new class in `/steps` with `start`, `received_data` and `stop` methods (inspire you from other classes)
2. For the vocal part, you can choose between `ask_smth`, `say_smth_and_catch_next` and `say_smth_and_return` or create a new .top in `/tops` (see Create a new .top)
3. In `/steps/views.py`:
    1. Add an import to your class
    2. Add your class in `action_class_map` with an action name
4. In `/tools/ApiWrapper/wrapper_config.json`: Add your action name in the `views` array


## In HRI-JS repo

1. Create a new [React Component](https://reactjs.org/docs/components-and-props.html#function-and-class-components)

    ```jsx
    class DoSomethingBetter extends React.Component {
        render() {
            return <h1>this header is fabulous</h1>;
        }
    }
    ```
2. Make sure you exported it
3. In `/src/controller/ViewStepBridge.js` 
    1. Import your component
    2. associate in `ViewClassMap` the chosen string and your component. 
    ```jsx
    const viewClassMap = {
        "doSomethingBetter": DoSomethingBetter
        ...
    }
    ```
