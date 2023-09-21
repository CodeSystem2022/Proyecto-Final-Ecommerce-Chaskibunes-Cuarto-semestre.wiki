# Aquí se encuentran el codigo de las paginas de login, register, perfil, checkoutpage y confirmación más su diseño

### **Login.jsx**
import axios from "axios";
import "bootstrap/dist/css/bootstrap.min.css";
import { useState } from "react";
import { Alert, Button, Col, Container, Form, Row } from "react-bootstrap";
import { useDispatch } from "react-redux";
import { useNavigate } from "react-router-dom";
import { setAuthenticated } from "../../reducer/userSlice.js";
import "../Register/FormStyles.css";

const LoginPage = () => {
  // Define estados para el email, contraseña, mensaje de error y carga
  const [inputs, setInputs] = useState({ email: "", password: "" });
  const [message, setMessage] = useState();
  const [loading, setLoading] = useState(false);

  const navigate = useNavigate();
  const dispatch = useDispatch();

  const { email, password } = inputs;
 // Maneja cambios en los campos de entrada del formulario
  const handleChange = (e) => {
    setInputs({ ...inputs, [e.target.name]: e.target.value });
  };
 // Maneja el proceso de inicio de sesión
  const handleLogin = async (e) => {
    e.preventDefault();
    if (email !== "" && password !== "") {
      const Usuario = {
        email,
        password,
      };
      setLoading(true);
      await axios
        .post("http://localhost:3000/login", Usuario)
        .then((res) => {
          const { data } = res;
          setMessage(data.message);
          setTimeout(() => {
            setMessage("");
            if (data.usuario && data.usuario.token) {
               // Al iniciar sesión con éxito, se almacenan los datos en sessionStorage
              sessionStorage.setItem("token", data.usuario.token);
              sessionStorage.setItem("nombre", data.usuario.nombre);
              sessionStorage.setItem("userId", data.usuario.id);
              // Se despacha una acción para autenticar al usuario en Redux
              dispatch(
                setAuthenticated({
                  isAuthenticated: true,
                  token: data.usuario.token,
                  userName: data.usuario.nombre,
                  userId: data.usuario.id,
                })
              );
            }
            // Redirige al usuario a la página de perfil después del inicio de sesión
            navigate(`/perfil`);
          }, 1500);
        })
        .catch((error) => {
          console.error(error);
          setMessage("Correo u contraseña incorrecta");
          setTimeout(() => {
            setMessage("");
          }, 1500);
        });
      setInputs({ email: "", password: "" });
      setLoading(false);
    }
  };

  return (
    <Container className="py-5 main-content">
      <Row className="justify-content-center">
        <Col md={24} className="text-center">
          <Form className="form" onSubmit={(e) => handleLogin(e)}>
            <h2 className="form-title">Iniciar Sesión</h2>
            <Form.Group className="mb-3 input-container">
              <Form.Group controlId="email">
                <Form.Label>Email</Form.Label>
                <Form.Control
                  onChange={handleChange}
                  value={email}
                  name="email"
                  type="email"
                  placeholder="Ingrese su email"
                  autoComplete="off"
                />
              </Form.Group>
              <Form.Group controlId="password">
                <Form.Label>Contraseña</Form.Label>
                <Form.Control
                  type="password"
                  placeholder="Ingrese su contraseña"
                  onChange={handleChange}
                  value={password}
                  name="password"
                  autoComplete="off"
                />
              </Form.Group>
            </Form.Group>
            <Button variant="primary" type="submit">
              {loading ? "Cargando..." : "Iniciar Sesión"}
            </Button>
            <p className="signup-link">
              ¿Aún no tienes cuenta?{" "}
              <b onClick={() => navigate("/registro")}>¡Regístrate!</b>
            </p>
          </Form>
        </Col>
      </Row>
      {message && (
        <Alert variant="dark" className="mt-3 text-bg-dark">
          {message}
        </Alert>
      )}
    </Container>
  );
};

export default LoginPage;

### **Register.jsx**
import axios from "axios";
import { useState } from "react";
import { Alert, Button, Col, Container, Form, Row } from "react-bootstrap";
import { useNavigate } from "react-router-dom";
import "./FormStyles.css";


const RegistroPage = () => {
  const [inputs, setInputs] = useState({
    email: "",
    nombre: "",
    password: "",
  });
  const [message, setMessage] = useState();
  const [loading, setLoading] = useState(false);

  const navigate = useNavigate();

  const { nombre, password, email } = inputs;

  const HandleChange = (e) => {
    setInputs({ ...inputs, [e.target.name]: e.target.value });
  };

  const onSubmit = async (e) => {
    e.preventDefault();
    if (nombre !== "" && password !== "" && email !== "") {
      const Usuario = {
        nombre,
        email,
        password,
      };
      
      setLoading(true);
      await axios
      .post("http://localhost:3000/register", Usuario)
      .then((res) => {
        const { data } = res;
        setMessage(data.message);
        setInputs({ nombre: "", password: "", email: "" });
        setTimeout(() => {
          setMessage("");
          navigate("/login");
        }, 1500);
      })
      .catch((error) => {
        console.error(error);
        setMessage("Hubo un error");
        setTimeout(() => {
          setMessage("");
        }, 1500);
      });

    setLoading(false);
  }};
  return (
    <Container className="py-5 main-content">
      <Row className="justify-content-center">
        <Col md={24} className="text-center">
          <Form className="form" onSubmit={(e) => onSubmit(e)}>
            <h2 className="form-title">Regístrate</h2>
            <Form.Group className="mb-3 input-container">
              <Form.Group controlId="name">
                <Form.Label>Nombre</Form.Label>
                <Form.Control
                  type="text"
                  placeholder="Ingrese su nombre"
                  onChange={(e) => HandleChange(e)}
                  value={nombre}
                  name="nombre"
                  autoComplete="off"
                />
              </Form.Group>
              <Form.Group controlId="email">
                <Form.Label>Email</Form.Label>
                <Form.Control
                  type="email"
                  placeholder="Ingrese su email"
                  onChange={(e) => HandleChange(e)}
                  value={email}
                  name="email"
                  autoComplete="off"
                />
              </Form.Group>
              <Form.Group controlId="password">
                <Form.Label>Contraseña</Form.Label>
                <Form.Control
                  type="password"
                  placeholder="Ingrese su contraseña"
                  onChange={(e) => HandleChange(e)}
                  value={password}
                  name="password"
                  autoComplete="off"
                />
              </Form.Group>
            </Form.Group>
            <Button className="details-button" variant="primary" type="submit">
              {loading ? "Cargando..." : "Registrarme"}
            </Button>
            <p className="signup-link">
              ¿Ya tienes una cuenta?{" "}
              <b onClick={() => navigate("/login")}>¡Inicia Sesión!</b>
            </p>
          </Form>
        </Col>
      </Row>
      {/* Muestra el mensaje usando el componente Alert de Bootstrap */}
      {message && (
        <Alert variant="dark" className="mt-3 text-bg-dark">
          {message}
        </Alert>
      )}
    </Container>
  );
};

export default RegistroPage;

### **FormStyles.css**
@import url("https://fonts.googleapis.com/css2?family=Poppins:wght@100;200;300;400;500;600;700;800;900&display=swap");
.form {
  background-color: #fff;
  display: block;
  padding: 1rem;
  max-width: 350px;
  border-radius: 0.5rem;
  box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1), 0 4px 6px -2px rgba(0, 0, 0, 0.05);
  font-family: "Poppins", sans-serif;

}
.main-content {
  margin-top: 60px;
}
.form-title {
  font-size: 1.25rem;
  line-height: 1.75rem;
  font-weight: 600;
  text-align: center;
  color: #000;
  font-family: "Poppins", sans-serif;

}

.input-container {
  position: relative;
}
.justify-content-center {
  margin: 42.25px;
}
.input-container input, .form button {
  outline: none;
  border: 1px solid #e5e7eb;
  margin: 8px 0;
}

.input-container input {
  background-color: #fff;
  padding: 1rem;
  padding-right: 3rem;
  font-size: 0.875rem;
  line-height: 1.25rem;
  width: 300px;
  border-radius: 0.5rem;
  font-family: "Poppins", sans-serif;
  box-shadow: 0 1px 2px 0 rgba(0, 0, 0, 0.05);
}
.signup-link{
  color: black;

  font-family: "Poppins", sans-serif;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
}
.signup-link a{
  color: black;
  font-weight: bolder;
  text-decoration: none;
  font-family: "Poppins", sans-serif;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
}
.signup-link a:hover{
  color: rgb(59, 59, 59);
}
.form .btn-primary {
  padding: 10px 20px;
  font-size: 16px;
  padding: 8px 16px;
  margin: 15px auto;
  display: block;
  background-color: transparent;
  border: none;
  border-radius: 999px;
  background-color: black;
  color: white;
  border: none;
  transition: background-color 0.3s, color 0.3s;
  font-weight: 500;
  font-family: 'Poppins', sans-serif;
  text-transform: uppercase;
}

.form .btn-primary:hover,
.form .btn-primary:active {
  background-color: rgb(85, 85, 85);
  color: black;
  outline: none;
  border: none;
}

.form .btn-primary:focus{
  outline: none;
  box-shadow: none;
  text-decoration: none;
}

### **Perfil.jsx**
import { useEffect, useState } from "react";
import { Alert, Button, Col, Container, Form, Row } from "react-bootstrap";
import "./PerfilStyle.css";
const Profile = () => {
  const [name, setName] = useState("");
  const [email, setEmail] = useState("");
  const [currentPassword, setCurrentPassword] = useState("");
  const [newPassword, setNewPassword] = useState("");
  const [message, setMessage] = useState("");
  const [loading, setLoading] = useState(false);
  const [userId, setUserId] = useState("");

  useEffect(() => {
    // Obtiene el userId de sessionStorage al cargar el componente
    const storedUserId = sessionStorage.getItem("userId");
    if (storedUserId) {
      setUserId(storedUserId);
    }
  }, []); // Se ejecuta una vez al cargar el componente
  // Maneja el cambio de nombre del usuario
  const handleChangeName = async (e) => {
    e.preventDefault();
    if (!name.trim()) {
      setMessage("Error: El campo de nombre no puede estar vacío");
      return;
    }
    try {
      setLoading(true);

      // Verifica si userId está definido y no es una cadena vacía antes de hacer la solicitud
      if (userId && userId.trim() !== "") {
        const response = await fetch(
          `http://localhost:3000/api/profile/update-name/${userId}`,
          {
            method: "PUT",
            headers: {
              "Content-Type": "application/json",
            },
            body: JSON.stringify({ newName: name }),
          }
        );

        const data = await response.json();

        if (response.ok) {
          setMessage(data.message);
          // Actualiza el estado con el nuevo nombre
          setName(data.usuario.nombre);

          // Actualiza el nombre en sessionStorage
          sessionStorage.setItem("nombre", data.usuario.nombre);
        } else {
          setMessage(data.error);
        }
      } else {
        setMessage("Error: userId no definido o es una cadena vacía");
      }
    } catch (error) {
      console.error("Error:", error);
      setMessage("Error al cambiar el nombre");
    } finally {
      setLoading(false);
    }
  };
  // Maneja el cambio de correo electrónico del usuario
  const handleChangeEmail = async (e) => {
    e.preventDefault();
    if (!email.trim()) {
      setMessage("Error: El campo de correo electrónico no puede estar vacío");
      return;
    }
    try {
      setLoading(true);

      // Verifica si userId está definido antes de hacer la solicitud
      if (userId) {
        const response = await fetch(
          `http://localhost:3000/api/profile/update-email/${userId}`,
          {
            method: "PUT",
            headers: {
              "Content-Type": "application/json",
            },
            body: JSON.stringify({ newEmail: email }),
          }
        );

        const data = await response.json();

        if (response.ok) {
          setMessage(data.message);
          // Actualiza el estado con el nuevo correo electrónico
          setEmail(data.usuario.email);
        } else {
          setMessage(data.error);
        }
      } else {
        setMessage("Error: userId no definido");
      }
    } catch (error) {
      console.error("Error:", error);
      setMessage("Error al cambiar el correo electrónico");
    } finally {
      setLoading(false);
    }
  };
  // Maneja el cambio de contraseña del usuario
  const handleChangePassword = async (e) => {
    e.preventDefault();
    if (!currentPassword.trim() || !newPassword.trim()) {
      setMessage("Error: Los campos de contraseña no pueden estar vacíos");
      return;
    }
    try {
      setLoading(true);

      // Verifica si userId está definido antes de hacer la solicitud
      if (userId) {
        const response = await fetch(
          `http://localhost:3000/api/profile/update-password/${userId}`,
          {
            method: "PUT",
            headers: {
              "Content-Type": "application/json",
            },
            body: JSON.stringify({
              currentPassword: currentPassword,
              newPassword: newPassword,
            }),
          }
        );

        const data = await response.json();

        if (response.ok) {
          setMessage(data.message);
          // Borra los campos de contraseña actual y nueva después de una actualización exitosa
          setCurrentPassword("");
          setNewPassword("");
        } else {
          setMessage(data.error);
        }
      } else {
        setMessage("Error: userId no definido");
      }
    } catch (error) {
      console.error("Error:", error);
      setMessage("Error al cambiar la contraseña");
    } finally {
      setLoading(false);
    }
  };
  return (
    <Container className="py-5 main-content">
      <Row className="justify-content-center">
        <Col className=" align-items-center d-flex">
          <Form className="btn-form">
            <h2 className="form-title">Cambiar Nombre</h2>
            <Form.Group className="mb-3 input-container">
              <Form.Control
                type="text"
                placeholder="Nombre"
                value={name}
                onChange={(e) => setName(e.target.value)}
              />
            </Form.Group>
            <Button
              variant="primary"
              type="submit"
              className="button-submit"
              onClick={handleChangeName}
              disabled={loading}
            >
              {loading ? "Cargando..." : "Cambiar Nombre"}
            </Button>
          </Form>
        </Col>
        <Col className=" align-items-center d-flex">
          <Form className="btn-form">
            <h2 className="form-title">Cambiar Correo Electrónico</h2>
            <Form.Group className="mb-3 input-container">
              <Form.Control
                type="email"
                placeholder="Correo Electrónico"
                value={email}
                onChange={(e) => setEmail(e.target.value)}
              />
            </Form.Group>
            <Button
              variant="primary"
              type="submit"
              className="button-submit"
              onClick={handleChangeEmail}
              disabled={loading}
            >
              {loading ? "Cargando..." : "Cambiar Correo Electrónico"}
            </Button>
          </Form>
        </Col>
        <Col className=" align-items-center d-flex">
          <Form className="btn-form">
            <h2 className="form-title">Cambiar Contraseña</h2>
            <Form.Group className="mb-3 input-container">
              <Form.Control
                type="password"
                placeholder="Contraseña Actual"
                value={currentPassword}
                onChange={(e) => setCurrentPassword(e.target.value)}
              />
            </Form.Group>
            <Form.Group className="mb-3 input-container">
              <Form.Control
                type="password"
                placeholder="Nueva Contraseña"
                value={newPassword}
                onChange={(e) => setNewPassword(e.target.value)}
              />
            </Form.Group>
            <Button
              variant="primary"
              type="submit"
              className="button-submit"
              onClick={handleChangePassword}
              disabled={loading}
            >
              {loading ? "Cargando..." : "Cambiar Contraseña"}
            </Button>
          </Form>
        </Col>
      </Row>
      {message && (
        <Row>
          <Col
            className="d-flex align-items-center d-flex col"
          >
            <Alert variant="dark" className="mt-4 text-bg-dark text-center">
              {message}
            </Alert>
          </Col>
        </Row>
      )}
    </Container>
  );
};

export default Profile;

### **PerfilStyle.css**
/* Estilo para el botón de Pagar */
.btn-form .button-submit {
  padding: 10px 20px;
  font-size: 16px;
  padding: 8px 16px;
  margin: 15px auto;
  display: block;
  background-color: transparent;
  border: none;
  border-radius: 999px;
  background-color: black;
  color: white;
  border: none;
  transition: background-color 0.3s, color 0.3s;
  font-weight: 500;
  font-family: "Poppins", sans-serif;
  text-transform: uppercase;
  margin-top: 20px;
}
.btn-form .button-submit:hover,
.btn-form .button-submit:active,
.btn-form .button-submit:focus {
  background-color: rgb(85, 85, 85);
  color: black;
  transition: all 0.4s ease-in-out;
  border: none;
  outline: none;
  box-shadow: none;
  text-decoration: none;
}
form {
  background-color: transparent;
}

### **CheckoutPage.jsx**
import {
  CardElement,
  Elements,
  useElements,
  useStripe,
} from "@stripe/react-stripe-js";
import { loadStripe } from "@stripe/stripe-js";
import { useState } from "react";
import {
  Alert,
  Button,
  Card,
  Col,
  Container,
  Form,
  Row,
  Spinner,
} from "react-bootstrap";
import { useDispatch, useSelector } from "react-redux";
import { useNavigate } from "react-router-dom";
import { STRIPE_PUBLIC_KEY } from "../../config/config.js";
import { clearCart, getTotalPrice } from "../../reducer/cartReducer.js";
import { selectIsAuthenticated } from "../../reducer/userSlice.js";
import "./checkoutPageStyle.css";
// Carga la clave pública de Stripe para inicializar la integración
const stripePromise = loadStripe(STRIPE_PUBLIC_KEY);

function CheckoutPage() {
  //Iniciamos useStripe y useElements
  const stripe = useStripe();
  const elements = useElements();

  // Seleccione los elementos del carrito desde Redux
  const cartItems = useSelector((state) => state.cart);
  const totalPrice = getTotalPrice(cartItems);

  // Verifica si el usuario está autenticado
  const isAuthenticated = useSelector(selectIsAuthenticated);
  const navigate = useNavigate();
  const dispatch = useDispatch();

  // Muestra mensajes de éxito y error
  const [successMessage, setSuccessMessage] = useState("");
  const [errorMessage, setErrorMessage] = useState("");

  // Controla la visualización del botón de "Cargando"
  const [loading, setLoading] = useState(false);

  // Almacena los datos de la orden (nombre, apellido, correo, dirección, teléfono y carrito de compras)
  const [orderData, setOrderData] = useState({
    firstName: "",
    lastName: "",
    email: "",
    shippingAddress: "",
    phone: "",
    cart: cartItems,
  });

  // Redirige al usuario si no está autenticado
  if (!isAuthenticated) {
    navigate("/inicio");
    return;
  }
  // Maneja cambios en los campos del formulario
  const handleInputChange = (event) => {
    const { name, value } = event.target;
    setOrderData({
      ...orderData,
      [name]: value,
    });
  };
  // Maneja el proceso de pago
  const handlePayment = async (event) => {
    event.preventDefault();

    if (!stripe || !elements) {
      return;
    }

    const cardElement = elements.getElement(CardElement);

    setLoading(true);

    // Valida que todos los campos obligatorios estén llenos
    if (
      !orderData.firstName ||
      !orderData.lastName ||
      !orderData.email ||
      !orderData.shippingAddress ||
      !orderData.phone
    ) {
      setErrorMessage("Por favor, complete todos los campos.");
      return;
    }

    // Crea un cliente de Stripe y obtiene un token de tarjeta
    const { token, error } = await stripe.createToken(cardElement);

    if (error) {
      console.error(error);
      setErrorMessage(
        "Hubo un problema al procesar su tarjeta. Por favor, inténtelo de nuevo."
      );
      setLoading(false);
    } else {
      // Datos de la orden
      const order = {
        firstName: orderData.firstName,
        lastName: orderData.lastName,
        email: orderData.email,
        shippingAddress: orderData.shippingAddress,
        phone: orderData.phone,
        stripeTokenId: token.id,
        totalAmount: totalPrice,
        cart: cartItems,
      };

      // Enviar los datos de la orden al backend para su procesamiento
      try {
        const response = await fetch("http://localhost:3000/procesar_pago", {
          method: "POST",
          headers: {
            "Content-Type": "application/json",
          },
          body: JSON.stringify(order),
        });

        if (response.ok) {
          const data = await response.json();
          if (data.success) {
            // Mostrar mensaje de éxito
            setSuccessMessage(
              "¡Pago exitoso! Redirigiendo a la página de confirmación..."
            );

            // Redirige al usuario a la página de confirmación y lo deja por 5 segundos
            setTimeout(() => {
              navigate(data.confirmationUrl);
            }, 5000);

            // Limpia el carrito después de 10 segundos
            setTimeout(() => {
              dispatch(clearCart());
              navigate("/inicio");
            }, 10000);
          }
        }
      } catch (error) {
        setErrorMessage("Hubo un problema al procesar su pedido.");
      }
    }
  };
  const cardStyle = {
    base: {
      fontSize: "16px",
      fontFamily: '"Poppins", sans-serif',
      marginBottom: "25px",
    },
  };
  return (
    <Container className="pay-container">
      <Row>
        <Col md={6} className="mb-3">
          <div>
            {/* Lista de productos en el carrito */}
            <Card>
              <Card.Header className="text-center">
                Productos Seleccionados
              </Card.Header>
              <Card.Body>
                {cartItems.map((product) => (
                  <div key={product.id} className="mb-3">
                    <Row className="align-items-center">
                      <Col sm={4}>
                        <img
                          src={product.image}
                          alt={product.name}
                          className="img-fluid"
                        />
                      </Col>
                      <Col sm={8}>
                        <Card.Title>{product.name}</Card.Title>
                        <Card.Text>Cantidad: {product.quantity}</Card.Text>
                        <Card.Text>
                          Subtotal: ${product.quantity * product.price}
                        </Card.Text>
                      </Col>
                    </Row>
                  </div>
                ))}
              </Card.Body>
              <Card.Footer className="text-center">
                <strong>Total: ${totalPrice}</strong>
              </Card.Footer>
            </Card>
          </div>
        </Col>
        <Col md={6}>
          <div className="div-form">
            <Form onSubmit={handlePayment} className="btn-form">
              <h2 className="text-center">Checkout</h2>
              {/* Campos del formulario */}
              <Form.Group>
                <Form.Label>Nombre:</Form.Label>
                <Form.Control
                  type="text"
                  name="firstName"
                  value={orderData.firstName}
                  onChange={handleInputChange}
                  placeholder="Ingrese su nombre"
                />
              </Form.Group>
              <Form.Group>
                <Form.Label>Apellido:</Form.Label>
                <Form.Control
                  type="text"
                  name="lastName"
                  value={orderData.lastName}
                  onChange={handleInputChange}
                  placeholder="Ingrese su apellido"
                />
              </Form.Group>
              <Form.Group>
                <Form.Label>Email:</Form.Label>
                <Form.Control
                  type="email"
                  name="email"
                  value={orderData.email}
                  onChange={handleInputChange}
                  placeholder="Ingrese su correo electrónico"
                />
              </Form.Group>
              <Form.Group>
                <Form.Label>Dirección de Envío:</Form.Label>
                <Form.Control
                  type="text"
                  name="shippingAddress"
                  value={orderData.shippingAddress}
                  onChange={handleInputChange}
                  placeholder="Ingrese su dirección de envío"
                />
              </Form.Group>
              <Form.Group>
                <Form.Label>Teléfono:</Form.Label>
                <Form.Control
                  type="number"
                  name="phone"
                  value={orderData.phone}
                  onChange={handleInputChange}
                  placeholder="Ingrese su número de teléfono"
                />
              </Form.Group>
              <Form.Group>
                <Form.Label>Información de Tarjeta:</Form.Label>
                <CardElement
                  options={{
                    style: cardStyle,
                    hidePostalCode: true,
                  }}
                  placeholder="Ingrese los detalles de su tarjeta"
                />
              </Form.Group>
              {successMessage && (
                <Alert variant="dark" className="mt-3 text-bg-dark">
                  {successMessage}
                </Alert>
              )}
              {errorMessage && (
                <Alert variant="dark" className="mt-3 text-bg-dark">
                  {errorMessage}
                </Alert>
              )}
              <Button
                variant="primary"
                type="submit"
                className="button-submit"
                disabled={loading} // Desactivar el botón cuando está cargando
              >
                {loading ? (
                  <>
                    Cargando... <Spinner animation="border" size="sm" />
                  </>
                ) : (
                  "Pagar"
                )}
              </Button>
            </Form>
          </div>
        </Col>
      </Row>
    </Container>
  );
}

export default function StripeCheckoutPage() {
  return (
    <Elements stripe={stripePromise}>
      <CheckoutPage />
    </Elements>
  );
}

### **CheckoutPageStyle.css**
@import url("https://fonts.googleapis.com/css2?family=Poppins:wght@100;200;300;400;500;600;700;800;900&display=swap");


.pay-container {
  margin-top: 40px;
  padding: 20px;
  border: 1px s;
  border-radius: 20px;
  color: black;
  background-color: gray;
  box-shadow: 0px 0px 5px rgba(0, 0, 0, 0.1);
  margin-top: 110px;
  margin-bottom: 110px;

}
.div-form .btn-form{
  color: black;
  width: 100%;
  font-family: "Poppins", sans-serif;
  background-color: white;
  padding: 20px;
  border-radius: 20px;
}

.form-group {
  margin-bottom: 20px;
}

.form-label {
  font-weight: bold;
  margin-top: 20px;
  font-size: 16px;
}

.form-control {
  border-radius: 5px;
}
/* Estilo para el botón de Pagar */
.btn-form .button-submit  {
  padding: 10px 20px;
  font-size: 16px;
  padding: 8px 16px;
  margin: 15px auto;
  display: block;
  background-color: transparent;
  border: none;
  border-radius: 999px;
  background-color: black;
  color: white;
  border: none;
  transition: background-color 0.3s, color 0.3s;
  font-weight: 500;
  font-family: 'Poppins', sans-serif;
  text-transform: uppercase;
  margin-top: 20px;
}
.btn-form .button-submit:hover,
.btn-form .button-submit:active,
.btn-form .button-submit:focus {
  background-color: rgb(85, 85, 85);
  color: black;
  font-weight: 500;
  transition: all 0.4s ease-in-out;
  border: none;
  outline: none;
  box-shadow: none;
  text-decoration: none;
}
/* Estilo para la sección de información de la tarjeta */
.form-group .card-element {
  margin-bottom: 40px; /* Espaciado inferior */
}
.card{
    border-radius: 20px;
    font-weight: bold;
    color: black;
}

### **Confirmation.jsx**
import { Alert, Container } from "react-bootstrap";
import { useSelector } from "react-redux";
import { getTotalPrice } from "../../reducer/cartReducer.js";
const ConfirmationPage = () => {
  // Obtener información de la compra desde Redux si lo tienes almacenado
  const cartItems = useSelector((state) => state.cart);
  const totalPrice = getTotalPrice(cartItems);

  return (
    <Container className="my-4">
      <div className="d-flex justify-content-center align-items-center vh-100">
        <Alert variant="success">
          <Alert.Heading>Pago Exitoso</Alert.Heading>
          <p>Tu compra se ha realizado con éxito. Gracias por tu pedido. Te hemos enviado un correo de confirmación.</p>
          {cartItems.length > 0 && (
            <div>
              <h5>Resumen de la compra:</h5>
              <ul>
                {cartItems.map((product) => (
                  <li key={product.id}>
                    {product.name} - Cantidad: {product.quantity} - Subtotal: $
                    {product.quantity * product.price}
                  </li>
                ))}
              </ul>
              <p>Total: ${totalPrice}</p>
            </div>
          )}
        </Alert>
      </div>
    </Container>
  );
};

export default ConfirmationPage;
