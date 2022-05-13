# SPA:  Add Cymatic Credential Defense to your Singe Page application.

## First steps

By configuring this feature, Cymatic will be able to provide Password strength criteria.  To provide this capability, the following steps must be followed.

## Inside your App’s code folder add a new js file named cymaticPassword.js and paste the next code.
- In case you are using a different framework than REACT, please don't forget to export the ```CyPassword``` component.

```javascript
import React, { Component } from "react";

const cymatic = {
  engine: window.CymaticXid,
  sdk: null,
};

cymatic.init = function (options = {}) {
  return new Promise(function (resolve, reject) {
    cymatic.engine.v2.init(options, function (error, sdk) {
      if (error) {
        return reject(error);
      }
      cymatic.sdk = sdk;
      return resolve(sdk);
    });
  });
};

cymatic.getSdk = async function () {
  return cymatic.sdk || (await cymatic.init());
};

class CyPassword extends Component {
  state = { criterias: [] };

  constructor(props) {
    console.log(props);
    super(props);
    this.passwordField = React.createRef();
  }

  async componentDidMount() {
    let sdk = await cymatic.getSdk();
    this.password = new sdk.PasswordField({ src: this.passwordField.current });
    this.password.on("off", this.printCriterias.bind(this));
    this.password.on("data", this.printCriterias.bind(this));
    this.password.on("empty", this.printCriterias.bind(this));
    this.password.on("validate", this.assignValid.bind(this));
    this.printCriterias({ type: "empty" });
  }

  printCriterias(event) {
    if (event.type == "off") {
      return this.setState({ criterias: [] });
    }
    let criterias = [];
    for (let criteria in this.password.criterias) {
      let color =
        event.type == "empty"
          ? "list-group-item list-group-item-secondary"
          : event.detail.failed.find((failed) => failed == criteria)
          ? "list-group-item list-group-item-danger"
          : "list-group-item list-group-item-success";
      criterias.push(
        <li style={styles.criterias} className={color} key={criteria}>
          {" "}
          {this.password.criterias[criteria].message}{" "}
        </li>
      );
    }
    this.setState({ criterias });
  }

  assignValid(event) {
    this.passwordField.current.valid = event.detail.isValid;
  }

  render() {
    return (
      <div>
        <input
          id="pass"
          onChange={() =>
            this.props.setPassInput(document.getElementById("pass").value)
          }
          cy-password=""
          ref={this.passwordField}
          type="password"
        />
        <ul
          style={styles.criteriaTemplate}
          className="list-group"
          cy-components=""
        >
          {" "}
          {this.state.criterias}{" "}
        </ul>
      </div>
    );
  }
}

const styles = {
  criterias: {
    fontSize: ".8rem",
    fontWeight: 0.5,
    lineHeight: 0.5,
    flexGrow: 1,
    margin: 1,
  },
  criteriaTemplate: {
    display: "flex",
    flexDirection: "row",
    flexWrap: "wrap",
  },
};

export default CyPassword;

```


## In the above code, at the render function, we had provide you with a generic html code which is 100% customizable. 
```html
      <div>
        <input
          id="pass"
          onChange={() =>
            this.props.setPassInput(document.getElementById("pass").value)
          }
          cy-password=""
          ref={this.passwordField}
          type="password"
        />
        <ul
          style={styles.criteriaTemplate}
          className="list-group"
          cy-components=""
        >
          {" "}
          {this.state.criterias}{" "}
        </ul>
      </div>
```


### In this example , inside the input we pass as props the input value so we can use it to validate if it meets the criteria in our Signup component which reside in another file. 
```javascript
this.props.setPassInput(document.getElementById("pass").value)
```
### As you can see, we printed in the DOM all the criterias inside a list.
```javascript
        <ul
          style={styles.criteriaTemplate}
          className="list-group"
          cy-components=""
        >
          {" "}
          {this.state.criterias}{" "}
        </ul>
```
## Now let's add some code to your SignUp component (where the submit form is coded).

### Insert the next code that validates if the password field meets the criterias, the field is searched and finded via query selector.
```javascript
  let validPswd = false;
  function validatePass(event) {
    let passwordElement = event.currentTarget.querySelector("[cy-password]");
    validPswd = passwordElement.valid;
  }
```

- The ``` letvalidPswd``` variable is provided so you can decide if the form can be submitted or not based on the password criteria achievement.

## Finally just one line is needed, inside your signUp component include the CyPassword component which you previously exported (mentioned in the first step of this guide). 
This way we obtain the password field value as a prop that can be used in our SignUp component, an example for this could be to validate if the password field & password confirmation fields coincide.

```html
<CyPassword setPassInput={setPassInput} required />
```


## Finally the next code example is from a signUp component which has an Alert and Signup validation using our CymaticPassword component and criteria:
- Note that Alert, submit handling,  authorization contexts, react-router-dom and react-bootstrap have been used for this example.
```javascript
import React, { useRef, useState, useEffect } from "react";
import { Form, Button, Card, Alert} from "react-bootstrap";
import { useAuth } from "../contexts/AuthContext";
import { Link, useNavigate } from "react-router-dom";
import CyPassword from "./cymaticPassword";

export const Signup = () => {
  const emailRef = useRef();
  const passwordConfirmRef = useRef();
  const { signup, currentUser } = useAuth();
  const [error, setError] = useState();
  const [loading, setLoading] = useState(false);
  const navigate = useNavigate();
  const [passInput, setPassInput] = useState("");
  const mountedRef = useRef(true);
  const [alert, setAlert] = useState(false);

  let validPswd = false;
  function validatePass(event) {
    let passwordElement = event.currentTarget.querySelector("[cy-password]");
    validPswd = passwordElement.valid;
  }

  function AlertDismissibleExample() {
    const [show, setShow] = useState(true);

    if (show) {
      return (
        <Alert variant="danger" onClose={() => setShow(false)} dismissible>
          <Alert.Heading>Warning! your password is too weak.</Alert.Heading>
          <p>Please choose a stronger password.</p>
        </Alert>
      );
    }
    return null;
  }

  async function handleSubmit() {
    console.log("Password meet criteria?", validPswd);
    if (validPswd == true) {
      if (passInput !== passwordConfirmRef.current.value) {
        return setError("Passwords do not match");
      }
      try {
        setError("");
        setLoading(true);
        await signup(emailRef.current.value, passInput);
        navigate("/board");
      } catch {
        setError("Failed to create an account");
      }
      setLoading("false");
    } else {
      setAlert(true);
      console.log("Password did not meet criteria");
    }
  }

  function callBoth(event) {
    event.preventDefault();
    validatePass(event);
    setTimeout(function () {
      handleSubmit(event);
    }, 1000);
  }

  useEffect(() => {
    return () => {
      mountedRef.current = false;
    };
  }, []);

  return (
    <>
      {alert ? <AlertDismissibleExample /> : null}
      <Card>
        <Card.Body>
          <h2 className="text-center mb-4">Cymatic Test Sign up</h2>
          {currentUser && currentUser.email}
          {error && <Alert variant="danger">{error}</Alert>}
          <Form onSubmit={callBoth}>
            <Form.Group id="form" className="mb-4">
              <Form.Label>Email</Form.Label>
              <Form.Control type="email" ref={emailRef} required />
              <Form.Label>Password</Form.Label>
              <div>
                <CyPassword setPassInput={setPassInput} required />
              </div>
              <Form.Label>Password Confirmation</Form.Label>
              <Form.Control type="password" ref={passwordConfirmRef} required />
            </Form.Group>
            <Button disabled={loading} className="w-100" type="submit">
              Sign Up
            </Button>
          </Form>
        </Card.Body>
      </Card>
      <div className="w-100 text-center mt-2">
        Already have an account? <Link to="/login">Login</Link>
      </div>
    </>
  );
};

![](https://user-images.githubusercontent.com/103959106/168346870-3b5cf4a2-d17b-4184-93cd-9eb94048bcba.PNG)

![Cred Defense Criterias](https://user-images.githubusercontent.com/103959106/168346870-3b5cf4a2-d17b-4184-93cd-9eb94048bcba.PNG)

