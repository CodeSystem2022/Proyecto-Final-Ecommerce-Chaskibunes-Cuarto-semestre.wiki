# Aquí se encuentran los codigos de los componentes Auth, Filter, Hero, Productos, Sobre Nostros

### **UserProfile.jsx**
import { useDispatch, useSelector } from "react-redux";
import { logout } from '../../reducer/userSlice.js';

function UserProfile() {
    // Obtenemos el estado del usuario del store de Redux utilizando el hook useSelector
  const user = useSelector(state => state.user);
   // Obtenemos la función dispatch del store de Redux utilizando el hook useDispatch
  const dispatch = useDispatch();

  //Función para manejar el evento de cierre de sesión
  const handleLogout = () => {
    // Despacha la acción "logout" que actualiza el estado de Redux para cerrar la sesión del usuario
    dispatch(logout());
  };

  return (
    <div>
      <h2>Perfil de Usuario</h2>
      {user.isAuthenticated ? (
        <div>
          <p>Nombre de usuario: {user.nombre}</p> {/* Muestra el nombre del cliente */}
          <p>Email: {user.email}</p>
          <button onClick={handleLogout}>Cerrar Sesión</button>
        </div>
      ) : (
        <p>No has iniciado sesión.</p>
      )}
    </div>
  );
}

export default UserProfile;

### **Filter.jsx**
import { ButtonGroup, ToggleButton } from "react-bootstrap";
import { useDispatch, useSelector } from "react-redux";
// Importa las acciones selectActiveFilter y setActiveFilter del archivo "FilterSlice.js" que esta en reducer
import {
  selectActiveFilter,
  setActiveFilter,
} from "../../reducer/FilterSlice.js";

const FilterBar = () => {
  // Obtenemos la función dispatch del store de Redux utilizando el hook useDispatch
  const dispatch = useDispatch();
  // Obtenemos el valor del filtro activo del store de Redux utilizando el selector selectAc
  const activeFilter = useSelector(selectActiveFilter);

  // Definimos un arreglo de objetos que representan diferentes opciones de filtro
  const filters = [
    { name: "All", value: "all" },
    { name: "iPhone", value: "iPhone" },
    { name: "iPad", value: "iPad Air" },
    { name: "TV & Home", value: "TV & Home" },
    { name: "Airpods", value: "Airpods Pro" },
    { name: "Watch", value: "Apple Watch" },
    { name: "Mac", value: "MacBook" },
  ];
  // Define una función para manejar el cambio de filtro
  const handleFilterChange = (filterValue) => {
    // Despacha la acción setActiveFilter para actualizar el filtro activo en el store de Redux
    dispatch(setActiveFilter(filterValue));
  };

  return (
    <ButtonGroup className="mb-2">
      {filters.map((filter) => (
        <ToggleButton
          key={filter.value}
          id={`filter-${filter.value}`}
          type="radio"
          variant="outline-primary"
          name="filters"
          value={filter.value}
          onChange={() => handleFilterChange(filter.value)}
          checked={activeFilter === filter.value}
        >
          {filter.name}
        </ToggleButton>
      ))}
    </ButtonGroup>
  );
};

export default FilterBar;

### **Hero.jsx**
import 'bootstrap/dist/css/bootstrap.min.css';
import { Button, Container } from "react-bootstrap";
import { Link } from 'react-scroll';
import "./HeroStyles.css";


const HeroSection = () => {
  return (
    <div className="hero-section">
      <Container className="hero-content">
        <h1 className="display-4">Bienvenido a Nuestra Apple Reseller</h1>
        <p className="lead">Somos distribuidores oficiales de Apple.</p>
        <Link to="productos" smooth={true} duration={100}>
          <Button variant="primary" size="lg" className='hero-button'>
            Ver Productos
          </Button>
        </Link>
      </Container>
    </div>
  );
};

export default HeroSection;

### **HeroStyles.css**
@import url("https://fonts.googleapis.com/css2?family=Poppins:wght@100;200;300;400;500;600;700;800;900&display=swap");
body {
  margin: 0;
  padding: 0;
  height: 100%;
}

.hero-section {
  position: relative;
  background-image: url("../../assets/apple.JPG");
  background-size: cover;
  background-repeat: no-repeat;
  background-position: center;
  color: white;
  display: flex; 
  justify-content: center;
  align-items: center; 
  font-family: "Poppins", sans-serif;
  padding: 250px 0px;
}
@media (max-width: 768px) {
  .hero-section {
    margin-top: 60px;
    padding: 65px 0px; 
    background-size: cover;
  }
}
.container {
  display: flex;
    justify-content: center;
    flex-direction: column;
    align-items: center;
}

.hero-section::before {
  content: "";
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-color: rgba(0, 0, 0, 0.8); 
}

/* Estilos para el título */
.display-4 {
  font-size: 3rem;
  font-weight: bold;
  margin-bottom: 20px;
  position: relative;
  z-index: 5;
  font-family: 'Poppins', sans-serif;
  text-align: center;
}

/* Estilos para el párrafo */
.lead {
  font-size: 1.5rem;
  margin-bottom: 40px;
  font-weight: bold;
  position: relative;
  text-align: center;
  z-index: 5;
  font-family: 'Poppins', sans-serif;
  
}

@media (max-width:768px){
  .display-4 {
    font-size: 1.5rem;
    font-weight: bold;
    margin-bottom: 20px;
    position: relative;
    z-index: 5;
    font-family: 'Poppins', sans-serif;
    text-align: center;
  }
  
  /* Estilos para el párrafo */
  .lead {
    font-size: 1rem;
    margin-bottom: 40px;
    font-weight: bold;
    position: relative;
    text-align: center;
    z-index: 5;
    font-family: 'Poppins', sans-serif;
    
  }
}

/* Estilos para el botón */
.hero-content .hero-button {
  font-size: 16px;
  padding: 8px 16px;
  margin: 0 auto;
  display: block;
  text-align: center;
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

.hero-content .hero-button:hover,
.hero-content .hero-button:active {
  background-color: rgb(85, 85, 85);
  color: black;
  transition: all .4s ease-in-out;
}

.hero-content .hero-button:focus {
  outline: none;
  box-shadow: none;
}

### **Productos.jsx**
import { Button, Card, Col, Container, Row } from "react-bootstrap";
import { useDispatch } from "react-redux";
import { Link } from "react-router-dom";
import { toast } from "react-toastify";
import "react-toastify/dist/ReactToastify.css";
import { addToCart } from "../../reducer/cartReducer.js";
import "./ProductoStyle.css";
import products from "./Products";

const Producto = () => {
  const dispatch = useDispatch();
  // Función para desplazarse al inicio de la página y cerrar la barra de navegación en dispositivos móviles
  const handleHomeClick = () => {
    window.scrollTo({ top: 0, behavior: "smooth" });
    document.querySelector(".navbar").click();
  };
  // Función para agregar un producto al carrito de compras y mostrar una notificación de éxito
  const handleAddToCart = (product) => {
    dispatch(addToCart(product));
    toast.success(`${product.name} se ha agregado al carrito`, {
      position: "top-right",
      autoClose: 3000,
      hideProgressBar: true,
    });
  };

  return (
    <Container id="productos" className="py-5">
      <h2 className="text-center mb-4">Productos destacados</h2>
      <Row>
        {products.map((product) => (
          <Col key={product.id} xs={12} sm={7} lg={4}>
            <Card className="mb-4 product-card">
              <Card.Img
                variant="top"
                src={product.image}
                className="product-image"
              />
              <Card.Body>
                <Card.Title>{product.name}</Card.Title>
                <Card.Text>{product.description}</Card.Text>
                <Card.Text>$ {product.price}</Card.Text>
                <Button
                  variant="primary"
                  onClick={() => handleAddToCart(product)}
                >
                  Agregar al carrito
                </Button>
                <Link to={`/productos/${product.id}`} onClick={handleHomeClick}>
                  <Button variant="primary">Más información</Button>
                </Link>
              </Card.Body>
            </Card>
          </Col>
        ))}
      </Row>
    </Container>
  );
};

export default Producto;

### **ProductosStyle.css**
@import url("https://fonts.googleapis.com/css2?family=Poppins:wght@100;200;300;400;500;600;700;800;900&display=swap");
body {
  background-color: #929292;
}
.py-5 .text-center {
  color: black;
}
/* Estilos para las imágenes de los productos */
.product-image {
  width: 100%;
  height: 325px;
  object-fit: cover;
  border-radius: 8px 8px 0 0;
}

/* Estilos para las cards de productos */
.product-card {
  border: none;
  border-radius: 8px;
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  background-color: rgb(170, 169, 169);
  transition: box-shadow 0.3s;
}

.product-card:hover {
  box-shadow: 0 8px 16px rgba(0, 0, 0, 0.1);
}

.product-card .card-body {
  padding: 10px 0px;
  display: flex;
  flex-direction: column;
  justify-content: center;
}

.product-card .card-title {
  font-size: 18px;
  font-weight: bold;
  margin-bottom: 8px;
  text-align: center;
  color: black;
  font-family: 'Poppins', sans-serif;
}

.product-card .card-text {
  font-size: 14px;
  color: black;
  text-align: center;
  font-family: 'Poppins', sans-serif;
  font-weight: 500;
}


/* Estilos para los botones */
.card-body a {
  text-decoration: none;
}
.product-card .btn {
  font-size: 16px;
  padding: 8px 16px;
  margin: 8px auto;
  display: block;
  background-color: transparent;
  border: none;
  border-radius: 999px;
  background-color: black;
  color: white;
  transition: background-color 0.3s, color 0.3s;
  font-weight: 500;
  font-family: 'Poppins', sans-serif;
  text-transform: uppercase;
}

.product-card .btn:hover {
  background-color: rgb(85, 85, 85);
  color: black;
  transition: all 0.4s ease-in-out;
}

.product-card .btn:focus {
  outline: none;
  box-shadow: none;
  text-decoration: none;
}
.row {
  align-items: center;
  justify-content: center;
}

/* Toast Mensaje */
.Toastify__toast-container {
  z-index: 9999;
}

.Toastify__toast {
  font-family: Arial, sans-serif;
  border-radius: 8px;
  padding: 12px 20px;
  font-size: 16px;
}

/* Toast confirmado */
.Toastify__toast--success {
  background-color: #4caf50;
  color: #ffffff;
}

/* Toast Error */
.Toastify__toast--error {
  background-color: #f44336;
  color: #ffffff;
}

/* Toast warning */
.Toastify__toast--warning {
  background-color: #ff9800;
  color: #ffffff;
}

/* Información toast */
.Toastify__toast--info {
  background-color: #2196f3;
  color: #ffffff;
}

/* Cerrar boton de toast */
.Toastify__close-button {
  color: inherit;
}

/* Ajuste de posición para las notificaciones en top right */
.Toastify__toast--top-right {
  top: 12px;
  right: 12px;
}

/* Animación para que se vea el toast y se esconda */
.Toastify__flip-enter, .Toastify__flip-exit {
  transform: translateY(100%);
  opacity: 0;
  transition: transform 0.3s ease, opacity 0.3s ease;
}

.Toastify__flip-enter-active, .Toastify__flip-exit-active {
  transform: translateY(0);
  opacity: 1;
}

### **Products.jsx**
import airPodsImage from "../../assets/productos/airpods.jpg";
import appleTVImage from "../../assets/productos/appletv.jpg";
import appleWatchImage from "../../assets/productos/applewatch.jpg";
import ipadAirImage from "../../assets/productos/ipad-air.jpg";
import iPhoneImage from "../../assets/productos/iphone-14-pro.jpg";
import macProImage from "../../assets/productos/macpro.jpg";

const products = [
  {
    id: "1",
    name: "iPhone 13 Pro Max",
    image: iPhoneImage,
    description: "Combina un elegante diseño con un potente rendimiento.",
    price: 999,
  },
  {
    id: "2",
    name: "MacBook Pro",
    image: macProImage,
    description: "Potente y elegante, ideal para profesionales.",
    price: 1999,
  },
  {
    id: "3",
    name: "iPad Air",
    image: ipadAirImage,
    description: "Versátil, portátil e impresionante pantalla.",
    price: 699,
  },
  {
    id: "4",
    name: "Apple Watch Series 7",
    image: appleWatchImage,
    description: "Herramienta de seguimiento de actividad física y salud.",
    price: 500,
  },
  {
    id: "5",
    name: "AirPods Pro",
    image: airPodsImage,
    description: "Sumérgete en un sonido de calidad sin cables.",
    price: 249,
  },
  {
    id: "6",
    name: "Apple TV",
    image: appleTVImage,
    description: "Disfruta de tus contenidos favoritos con Apple TV.",
    price: 149,
  },
];

export default products;

### **SobreNosotros.jsx**
import 'bootstrap/dist/css/bootstrap.min.css';
import { Col, Container, Row } from "react-bootstrap";
import { BsHeadset, BsShieldLock, BsTruck } from "react-icons/bs";
import "./SobreNostrosStyle.css";

const SobreNosotros = () => {
  return (
    <Container className="py-5">
      <Row>
        <h1 className='title'>Sobre Nostros</h1>
        <Col xs={12} md={4} className="mb-4 text-center">
          <BsTruck size={48} />
          <h3>Envío rápido</h3>
          <p>Entrega en 24 horas</p>
        </Col>
        <Col xs={12} md={4} className="mb-4 text-center">
          <BsShieldLock size={48} />
          <h3>Pagos seguros</h3>
          <p>Transacciones encriptadas</p>
        </Col>
        <Col xs={12} md={4} className="mb-4 text-center">
          <BsHeadset size={48} />
          <h3>Atención al cliente</h3>
          <p>Soporte 24/7</p>
        </Col>
      </Row>
    </Container>
  );
};

export default SobreNosotros;

### **SobreNosotrosStyle.css**
@import url("https://fonts.googleapis.com/css2?family=Poppins:wght@100;200;300;400;500;600;700;800;900&display=swap");

.py-5 {
  padding-top: 3rem !important;
  padding-bottom: 3rem !important;
}
.title{
  display: flex;
  justify-content: center;
  align-items: center;
  text-align: center;
  font-weight: bold;
  padding-bottom: 40px;
  font-family: 'Poppins', sans-serif;
  color: black;
}
h3 {
  font-size: 24px;
  font-weight: bold;
  margin-bottom: 0.5rem;
  font-family: 'Poppins', sans-serif;
}

p {
  font-size: 16px;
  font-family: 'Poppins', sans-serif;
}
