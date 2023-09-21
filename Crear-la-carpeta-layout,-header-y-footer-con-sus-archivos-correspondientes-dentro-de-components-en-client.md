# Aquí se encuentran los codigos de los componentes layout, header y footer

### **NavComponent**
import { createSlice } from "@reduxjs/toolkit";

const userSlice = createSlice({
  name: "user", // El nombre del slice, utilizado para identificarlo en el store de Redux
  initialState: {
    isAuthenticated: false, // Estado inicial: el usuario no está autenticado
    nombre: "", // Nombre del usuario, inicialmente vacío
    token: "", // Token de autenticación, inicialmente vacío
  },
  reducers: {
    setAuthenticated: (state, action) => {
      // Este reducer actualiza el estado de autenticación y el nombre del usuario
      state.isAuthenticated = action.payload.isAuthenticated;
      state.nombre = action.payload.userName;
    },
    login: (state, action) => {
      // Este reducer actualiza el estado después de un inicio de sesión exitoso
      state.isAuthenticated = true;
      state.nombre = action.payload.nombre;
      state.token = action.payload.token;
      state.email = action.payload.email;
      // Almacenar datos en el session Storage
      sessionStorage.setItem("token", action.payload.token);
      sessionStorage.setItem("nombre", action.payload.nombre);
      localStorage.setItem("userId", action.payload.id);
    },
    logout: (state) => {
      // Este reducer actualiza el estado después de cerrar sesión
      state.isAuthenticated = false;
      state.nombre = ""; // Limpiamos 'nombre' en el estado
      state.id = ""; // Limpiamos 'id' en el estado
      // Eliminar datos del Session Storage
      sessionStorage.removeItem("token");
      sessionStorage.removeItem("nombre");
      localStorage.removeItem("userId");
      sessionStorage.removeItem("userId");

    },
    updateNameInAuthentication: (state, action) => {
      // Este reducer actualiza el nombre de usuario y el id en el estado
      state.nombre = action.payload.nombre;
      state.id = action.payload.id;
    },
  },
});

export const { setAuthenticated, logout, login, updateNameInAuthentication } =
  userSlice.actions;
export const selectIsAuthenticated = (state) => state.user.isAuthenticated;
export const selectUserName = (state) => state.user.nombre;
export const selectToken = (state) => state.user.token;

export default userSlice.reducer;

### **NavbarSyle.css**
@import url("https://fonts.googleapis.com/css2?family=Poppins:wght@100;200;300;400;500;600;700;800;900&display=swap");

.navbar-custom {
  background-color: #343434;
  color: white;
}


/* Estilos para los enlaces en el Navbar */
.navbar-custom .nav-link {
  color: white;
  font-size: 18px;
  padding: 10px 15px;
  border-radius: 5px;
  transition: background-color 0.2s ease-in-out;
  font-family: 'Poppins', sans-serif;
}


.navbar-custom .nav-link:hover {
  color:  gray;
  text-decoration: none;
  transition: all .3s ease-in-out;
}


.navbar-custom .navbar-brand {
  padding-right: 20px; 
}

.navbar-custom .navbar-nav {
  width: 100%; 
  justify-content: flex-end; 
}

.navbar-custom .navbar-nav .nav-link {
  font-size: 17px;
  font-family: 'Poppins', sans-serif;
}


/* Estilos para el ícono del carrito */
.cart-icon svg {
  margin-right: 5px;
}

/* Estilos para el contador */
.cart-icon {
  display: flex;
  text-align: center;
  position: relative;
  align-items: center;
  color: white;
  padding: 2px 8px;
  cursor: pointer;
  font-family: 'Poppins', sans-serif;
}
@media (max-width: 991px){
  .cart-icon {
   padding: 10px 15px;
  }
}
.cart-icon-img {
  width: 25%; 
  margin-right: 8px; 
}
.cart-icon:hover{
  color: gray;
  transition: all .3s;
}
.cart-item {
  display: flex;
  align-items: center;
  cursor: pointer;
  font-family: 'Poppins', sans-serif;
  margin-bottom: 20px;
}
.remove-icon {
  cursor: pointer;
}
.quantity{
  margin-bottom: 10px;
}
.quantity span{
  margin: 10px;
  font-family: 'Poppins', sans-serif;
}
.quantity button {
  font-family: 'Poppins', sans-serif;
  background-color: black;
  color: white;
  transition: background-color 0.3s, color 0.3s;
  border-radius: 20px;
}
.quantity button:hover,
.quantity button:active  {
  background-color: gray;
  color: black;
  transition: all .4s ease-in-out;
}
/* Estilos para el botón */
.nav-content-model .buy-button {
  font-size: 16px;
  display: block;
  background-color: transparent;
  border: none;
  border-radius: 999px;
  background-color: rgb(23, 156, 30);
  color: white;
  transition: background-color 0.3s, color 0.3s;
  font-weight: 500;
  font-family: 'Poppins', sans-serif;

}

.nav-content-model .buy-button:hover,
.nav-content-model .buy-button:active {
  background-color: green;
  color: black;
  transition: all .4s ease-in-out;
}

.nav-content-model .buy-button:focus {
  outline: none;
  box-shadow: none;
}

.nav-content-model .clean-button {
  font-size: 16px;
  display: block;
  background-color: transparent;
  border: none;
  border-radius: 999px;
  background-color: rgb(194, 39, 39);
  color: white;
  transition: background-color 0.3s, color 0.3s;
  font-weight: 500;
  font-family: 'Poppins', sans-serif;

}

.nav-content-model .clean-button:hover,
.nav-content-model .clean-button:active {
  background-color: red;
  color: black;
  transition: all .4s ease-in-out;
}

.nav-content-model .clean-button:focus {
  outline: none;
  box-shadow: none;
}

.nav-content-model .clear-button {
  font-size: 16px;
  display: block;
  background-color: transparent;
  border: none;
  border-radius: 999px;
  background-color: black;
  color: white;
  transition: background-color 0.3s, color 0.3s;
  font-weight: 500;
  font-family: 'Poppins', sans-serif;

}

.nav-content-model .clear-button:hover,
.nav-content-model .clear-button:active {
  background-color: gray;
  color: black;
  transition: all .4s ease-in-out;
}

.nav-content-model .clear-button:focus {
  outline: none;
  box-shadow: none;
}
.modal-title {
  font-family: 'Poppins', sans-serif;
}
.cart-item-details h5{
  font-family: 'Poppins', sans-serif;
}
.total-price {
  border-top: var(--bs-modal-footer-border-width) solid var(--bs-modal-footer-border-color);
}
.total-price h5{
  font-family: 'Poppins', sans-serif;
  margin-top: 10px;
}

.navbar-toggler {
  border: none;
  box-shadow: none;
}
button:focus:not(:focus-visible) {
  box-shadow: none;
}

.modal-footer-second .close-button {
  font-size: 16px;
  display: block;
  background-color: transparent;
  border: none;
  border-radius: 999px;
  background-color: black;
  color: white;
  transition: background-color 0.3s, color 0.3s;
  font-weight: 500;
  font-family: 'Poppins', sans-serif;

}

.modal-footer-second .close-button:hover,
.modal-footer-second .close-button:active {
  background-color: gray;
  color: black;
  transition: all .4s ease-in-out;
}
.modal-footer-second .close-button:focus {
  outline: none;
  box-shadow: none;
}
.profile:hover{
  background-color: gray;
}

### **Logo.jsx**
import AppleLogo from '../../assets/Chaskibunes_apple_store.png';

const Logo = () => {
  return <img src={AppleLogo} alt="Apple Logo" style={{ height: '40px' }} />;
};

export default Logo;

### **CartComponent.jsx**
import { faShoppingCart, faTrashAlt } from "@fortawesome/free-solid-svg-icons";
import { FontAwesomeIcon } from "@fortawesome/react-fontawesome";
import { useState } from "react"; // Importa el hook useState de React para gestionar el estado
import { Button, Modal } from "react-bootstrap";
import { useDispatch, useSelector } from "react-redux"; // Importa funciones y selectores de Redux para el carrito y la autenticación del usuario
import { useNavigate } from "react-router-dom";
import { toast } from "react-toastify"; // Importa la función toast de react-toastify para mostrar notificaciones de tostadas
import "react-toastify/dist/ReactToastify.css";
/* Importa acciones y selectores relacionados con el carrito y la autenticación del usuario desde el archivo "cartReducer.js" y
"userSlice.js" respectivamente*/
import {
  adjustQuantity,
  clearCart,
  closeCart,
  getTotalItemsInCart,
  getTotalPrice,
  removeFromCart,
} from "../../reducer/cartReducer.js";
import { selectIsAuthenticated } from "../../reducer/userSlice.js";
import "./NavbarStyles.css";

const Cart = () => {
  // Obtiene el estado del carrito y la autenticación del usuario desde Redux
  const cart = useSelector((state) => state.cart);
  const isAuthenticated = useSelector(selectIsAuthenticated);
  // Obtiene la función dispatch del store de Redux
  const dispatch = useDispatch();
  // Define un estado local para controlar la apertura y cierre del modal del carrito
  const [showCartModal, setShowCartModal] = useState(false);
  // Obtiene la función de navegación para redirigir a otras páginas
  const navigate = useNavigate();
  // Define una función para manejar el proceso de pago o redireccionamiento según el estado del carrito y la autenticación
  const handleCheckout = () => {
    if (cart.length === 0) {
      // Muestra el modal si el carrito está vacío
      setShowCartModal(true);
    } else {
      if (isAuthenticated) {
        // Redirige al usuario a la página de checkout si está autenticado y cierra el carrito
        setShowCartModal(false);
        navigate("/checkout");
        dispatch(closeCart());
      } else {
        // Redirige al usuario a la página de inicio de sesión si no está autenticado y cierra el carrito
        setShowCartModal(false);
        navigate("/login");
        dispatch(closeCart());
      }
    }
  };

  return (
    <>
      <div className="cart-icon" onClick={() => setShowCartModal(true)}>
        <FontAwesomeIcon icon={faShoppingCart} size="20" />
        <span className="cart-count">{getTotalItemsInCart(cart)}</span>
      </div>

      <Modal show={showCartModal} onHide={() => setShowCartModal(false)}>
        <Modal.Header closeButton>
          <Modal.Title>Carrito de Compras</Modal.Title>
        </Modal.Header>
        <Modal.Body>
          {cart.length === 0 ? (
            <p>El carrito está vacío</p>
          ) : (
            <>
              {cart.map((product) => (
                <div key={product.id} className="cart-item">
                  <img
                    src={product.image}
                    alt={product.name}
                    className="cart-icon-img"
                  />
                  <div className="cart-item-details">
                    <h5>{product.name}</h5>
                    <p>Precio: ${product.price}</p>
                    <div className="quantity">
                      <button
                        onClick={() => {
                          if (product.quantity > 1) {
                            dispatch(
                              adjustQuantity({ id: product.id, change: -1 })
                            );
                          } else {
                            toast.info(
                              `¡${product.name} ha sido eliminado del carrito!`,
                              {
                                position: "top-right",
                                autoClose: 3000,
                                hideProgressBar: true,
                              }
                            );
                            dispatch(removeFromCart(product.id));
                          }
                        }}
                      >
                        -
                      </button>
                      <span>{product.quantity}</span>
                      <button
                        onClick={() =>
                          dispatch(
                            adjustQuantity({ id: product.id, change: 1 })
                          )
                        }
                      >
                        +
                      </button>
                    </div>
                    <FontAwesomeIcon
                      icon={faTrashAlt}
                      className="remove-icon"
                      onClick={() => {
                        dispatch(removeFromCart(product.id));
                        toast.info(
                          `¡${product.name} ha sido eliminado del carrito!`,
                          {
                            position: "top-right",
                            autoClose: 3000,
                            hideProgressBar: true,
                          }
                        );
                      }}
                    />
                  </div>
                </div>
              ))}
              <div className="total-price">
                <h5>Total: ${getTotalPrice(cart)}</h5>
              </div>
            </>
          )}
        </Modal.Body>
        {cart.length > 0 && (
          <Modal.Footer className="nav-content-model">
            <Button
              onClick={() => {
                dispatch(clearCart());
                toast.info("¡El carrito se ha vaciado!", {
                  position: "top-right",
                  autoClose: 3000,
                  hideProgressBar: true,
                });
              }}
              variant="primary"
              size="lg"
              className="clean-button"
            >
              Vaciar Carrito
            </Button>
            <Button
              onClick={handleCheckout}
              variant="primary"
              size="lg"
              className="buy-button"
            >
              Finalizar Compra
            </Button>
            <Button
              onClick={() => setShowCartModal(false)}
              variant="primary"
              size="lg"
              className="clear-button"
            >
              Cerrar
            </Button>
          </Modal.Footer>
        )}
      </Modal>
    </>
  );
};

export default Cart;

### **Footer.jsx**
import {
  faInstagram,
  faTwitter,
  faYoutube,
} from "@fortawesome/free-brands-svg-icons";
import { FontAwesomeIcon } from "@fortawesome/react-fontawesome";
import "bootstrap/dist/css/bootstrap.min.css";
import { Button, Col, Container, Nav, Row } from "react-bootstrap";
import { Link } from "react-router-dom"; // Importamos el componente Link de react-router-dom para manejar enlaces internos
import LogoFooter from "../../assets/Chaskibunes_apple_store.png";
import "./FooterStyle.css";

const Footer = () => {
  // Definimos una función para manejar el clic en el enlace de Inicio en el footer
  const handleHomeClick = () => {
      // Hace scroll hacia arriba de la página con un efecto suave
    window.scrollTo({ top: 0, behavior: "smooth" });
    // Simula un clic en el botón de la barra de navegación (navbar) para cerrar el menú si está abierto
    document.querySelector(".navbar").click();
  };
  
  return (
    <footer className="footer">
      <Container fluid className="container__footer">
        <Row className="row__information-footer">
          <Col className="box__footer logo-footer">
            <Link to="/inicio" onClick={handleHomeClick}>
              <img src={LogoFooter} alt="Logo" />
            </Link>
          </Col>
          <Col className="box__footer">
            <h2>Enlaces rápidos</h2>
            <Nav.Link as={Link} to="/inicio" onClick={handleHomeClick}>
              Inicio
            </Nav.Link>
            <Nav.Link as={Link} to="/sobre-nosotros" onClick={handleHomeClick}>
              Sobre Nosotros
            </Nav.Link>
            <Nav.Link as={Link} to="/productos" onClick={handleHomeClick}>
              Productos
            </Nav.Link>
            <Nav.Link as={Link} to="/contacto" onClick={handleHomeClick}>
              Contacto
            </Nav.Link>
            <Nav.Link as={Link} to="/login" onClick={handleHomeClick}>
              Iniciar Sesión
            </Nav.Link>
            <Nav.Link as={Link} to="/registro" onClick={handleHomeClick}>
              Registrarse
            </Nav.Link>
          </Col>
          <Col className="box__footer">
            <h2>Contáctenos</h2>
            <div className="box__contact-footer">
              <Link to="/contacto" onClick={handleHomeClick}>
                <Button variant="primary" size="lg" className="footer-button">
                  Contacto
                </Button>
              </Link>
            </div>
          </Col>
        </Row>
        <Row className="row__copyright-footer">
          <Col
            xs={12}
            md={6}
            className="text-center text-md-start "
          >
            <p className="mb-0">
              Copyright © 2023 Chaskibunes Apple Store - Todos los derechos
              reservados.
            </p>
          </Col>
          <Col xs={12} md={6} className="socialMedia text-center text-md-end">
            <a target="_blank" href="#">
              <FontAwesomeIcon icon={faYoutube} />
            </a>
            <a target="_blank" href="#">
              <FontAwesomeIcon icon={faInstagram} />
            </a>
            <a target="_blank" href="#">
              <FontAwesomeIcon icon={faTwitter} />
            </a>
          </Col>
        </Row>
      </Container>
    </footer>
  );
};

export default Footer;

### **FooterStyle.css**
@import url("https://fonts.googleapis.com/css2?family=Poppins:wght@100;200;300;400;500;600;700;800;900&display=swap");
.footer {
  width: 100%;
  background-color: #343434;
  font-family: 'Poppins', sans-serif;
}
.container__footer {
  max-width: 1200px;
  margin: auto;
  padding: 0px 20px;
}
.row__information-footer {
  display: flex;
  flex-wrap: wrap;
  justify-content: space-around;
}
.box__footer {
  display: flex;
  flex-direction: column;
  margin: 20px;
  justify-content: center;
  align-items: center;
  padding: 30px;
  text-align: center;
}

.box__footer a {
  margin-top: 6px;
  color: white;
  font-size: 16px;
  transition: all 300ms;
  text-decoration: none;
}
.box__footer a:hover,
.box__footer a:active {
  color: black;
}
.box__footer a:focus{
  color: white;
}
.box__footer:nth-child(1) img {
  width: 180px;
}
.box__footer {
  display: flex;
  flex-direction: column;
  margin: 20px;
}
.box__footer h2 {
  font-size: 20px;
  font-weight: 500;
  padding-bottom: 20px;
  color: white;
  display: flex;
  text-align: center;
  justify-content: center;
}
.box__contact-footer {
  margin-top: 18px;
  display: flex;
}
/*Copyright*/
.row__copyright-footer {
  padding: 20px 0px;
  display: flex;
  border-top: 1px solid white;
}
.pe-md-5{
  display: flex;
}
.row__copyright-footer p {
  font-size: 14px;
  color: white;
  text-decoration: none;
  display: flex;
  justify-content: center;
}

/*Estilos para social media al lado de copyright*/

.footer .socialMedia a {
  margin: 0px 4px;
  color: white;
}
.footer .socialMedia a:hover {
  color: gray;
}

/* Estilos para el botón */
.box__contact-footer .footer-button {
  font-size: 16px;
  padding: 8px 16px;
  margin: 0 auto;
  display: block;
  background-color: transparent;
  border: none;
  border-radius: 999px;
  background-color: black;
  color: white;
  transition: background-color 0.3s, color 0.3s;
  font-weight: 500;
  position: relative;
  z-index: 5;
  font-family: 'Poppins', sans-serif;

}

.box__contact-footer .footer-button:hover,
.box__contact-footer .footer-button:active {
  background-color: rgb(85, 85, 85);
  font-weight: 500;
  color: black;
  transition: all .4s ease-in-out;
}

.box__contact-footer .footer-button:focus {
  outline: none;
  box-shadow: none;
}

