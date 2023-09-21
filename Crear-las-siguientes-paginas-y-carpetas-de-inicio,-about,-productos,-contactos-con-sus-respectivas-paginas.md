# Aquí se encuentran los codigos de las paginas de inicio, about, productos y contactos con su diseño

### **inicio.jsx**
import Hero from '../../components/Hero/Hero';
import Producto from '../../components/Productos/Productos';
import SobreNosotros from '../../components/SobreNostros/SobreNosotros';

const Inicio = () => {
  return (
    <>
        <Hero />
        <SobreNosotros />
        <Producto />
    </>
  );
};

export default Inicio;

### **SobreNosotros.jsx**
import 'bootstrap/dist/css/bootstrap.min.css';
import { Col, Container, Row } from "react-bootstrap";
import './about.css';

const About = () => {
  return (
    <Container className="py-5 about-container">
      <Row className='about-row'>
        <Col xs={12} className="text-center mb-4">
          <h1 className="title">Sobre Nosotros</h1>
        </Col>
        <Col xs={12} md={6}>
          <p className="description">
            En <span className="brand-name">Apple Reseller Argentina</span>, nuestra pasión es llevar la magia de Apple directamente a tus manos. Como un reseller oficial de Apple, nos enorgullece brindarte una selección excepcional de productos Apple, desde los innovadores iPhone y iPad hasta las potentes MacBook y las experiencias inmersivas de Apple Watch.
          </p>
          <p className="description">
            Nuestra tienda está ubicada en el corazón de Argentina, y hemos estado sirviendo a la comunidad con productos de alta calidad y un servicio incomparable. Nuestro equipo dedicado y apasionado está listo para asesorarte en la elección de productos que se adapten a tus necesidades y estilo de vida.
          </p>
        </Col>
        <Col xs={12} md={6}>
          <p className="description">
            Con <span className="brand-name">Apple Reseller Argentina</span>, no solo obtienes productos excepcionales, sino que también experimentas un envío rápido y seguro. Nuestro compromiso con la seguridad y la privacidad se refleja en nuestras transacciones encriptadas y en la protección de tus datos personales.
          </p>
          <p className="description">
            Además, nuestra atención al cliente es inigualable. Estamos aquí para responder a tus preguntas y brindarte asistencia las 24 horas del día, los 7 días de la semana. Tu satisfacción es nuestra prioridad número uno.
          </p>
        </Col>
      </Row>
    </Container>
  );
};

export default About;

### **about.css**
@import url("https://fonts.googleapis.com/css2?family=Poppins:wght@100;200;300;400;500;600;700;800;900&display=swap");
.about-container {
  background-color: gray;
  padding: 60px;
  border-radius: 20px;
  margin-top: 140px;
  margin-bottom: 110px;
  text-align: justify;
}

.title {
  font-size: 36px;
  font-weight: bold;
  margin-bottom: 30px;
  font-family: "Poppins", sans-serif;
}

.brand-name {
  color: black;
  font-weight: bold;
  font-family: "Poppins", sans-serif;
}

.description {
  font-size: 18px;
  color: black;
  line-height: 1.6;
  margin-bottom: 20px;
  font-family: "Poppins", sans-serif;
}

### **ProductsDetails.jsx**
import { Button, Col, Container, Image, Row } from "react-bootstrap";
import { useDispatch } from "react-redux";
import { useParams } from "react-router-dom";
import { toast } from "react-toastify";
import "react-toastify/dist/ReactToastify.css";
import { addToCart } from "../../reducer/cartReducer.js";
import "./ProductosDetails.css";
import products from "./Productsdetail.jsx";

const ProductDetails = () => {
  const dispatch = useDispatch();
  const { productId } = useParams(); // Obtiene el id del producto de los parámetros de la URL
  const product = products.find((product) => product.id === productId); // Busca el producto por su id

  // Verifica si el producto existe
  if (!product) {
    return <p>Producto no encontrado</p>;
  }

  // Maneja la función para agregar un producto al carrito
  const handleAddToCart = (product) => {
    dispatch(addToCart(product));
    toast.success(`${product.name} se ha agregado al carrito`, {
      position: "top-right",
      autoClose: 3000,
      hideProgressBar: true,
    });// Muestra una notificación de éxito utilizando react-toastify
  };
  return (
    <Container className="product-details-container py-5">
      <Row className="product-details-row">
        <Col xs={12} md={5}>
          <Image
            src={product.image}
            alt={product.name}
            className="product-details-image"
          />
        </Col>
        <Col xs={12} md={7} className="product-details-content">
          <h2 className="product-details-title">{product.name}</h2>
          <p className="product-details-description">{product.description}</p>
          <p className="product-details-price">$ {product.price}</p>
          <Button
            variant="primary"
            className="product-details-button"
            onClick={() => handleAddToCart(product)}
          >
            Agregar al carrito
          </Button>
        </Col>
      </Row>
    </Container>
  );
};
export default ProductDetails;

### **Productos.jsx**
import { Button, Card, Col, Container, Row } from "react-bootstrap";
import { useDispatch, useSelector } from "react-redux";
import { Link } from "react-router-dom";
import { toast } from "react-toastify";
import "react-toastify/dist/ReactToastify.css";
import FilterBar from "../../components/Filter/Filter";
import "../../components/Productos/ProductoStyle.css";
import { setActiveFilter } from "../../reducer/FilterSlice";
import { addToCart } from "../../reducer/cartReducer.js";
import products from "./Products";

const Producto = () => {
  const activeFilter = useSelector((state) => state.filter.activeFilter);
  const dispatch = useDispatch();

  // Filtra los productos según el filtro activo
  const filteredProducts = products.filter(
    (product) => activeFilter === "all" || product.category === activeFilter
  );
  // Determina la clase de columna (Bootstrap) en función del filtro activo
  const getColumnClassName = (filter) => {
    return filter === "all" ? "col-lg-4" : "col-lg-11, col-sm-11";
  };
  // Maneja la función para agregar un producto al carrito
  const handleAddToCart = (product) => {
    dispatch(addToCart(product));
    toast.success(`${product.name} se ha agregado al carrito`, {
      position: "top-right",
      autoClose: 3000,
      hideProgressBar: true,
    });
  };
  return (
    <Container id="productos" className="py-5 main-content">
      <h2 className="text-center mb-4">Nuestros Productos</h2>
      <FilterBar applyFilters={(filter) => dispatch(setActiveFilter(filter))} />
      <Row>
        {filteredProducts.map((product) => (
          <Col
            key={product.id}
            xs={12}
            sm={7}
            className={getColumnClassName(activeFilter)}
          >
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

                <Link to={`/productos/${product.id}`}>
                  <Button className="btn" variant="primary">
                    Más información
                  </Button>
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

### **ProductosDetails.css**
@import url("https://fonts.googleapis.com/css2?family=Poppins:wght@100;200;300;400;500;600;700;800;900&display=swap");

.row{
  align-items: unset;
  margin-top: 20px;
}
.product-details-container {
  padding: 13px;
}
.main-content {
  margin-top: 60px;
}
.product-details-row {
  display: flex;
  align-items: center;
  margin: 74px;

}

.product-details-image {
  width: 100%;
  max-width: 400px;
  height: auto;
  border-radius: 10px;
  margin-right: 20px; 
}

.product-details-content {
  flex: 1; 
  background-color: rgb(61, 61, 61);
  color: white;
  padding: 20px;
  border-radius: 10px;
  margin-top: 20px;
}

.product-details-title {
  font-size: 24px;
  margin-bottom: 10px;
}

.product-details-description {
  font-size: 16px;
  margin-bottom: 20px;
}

.product-details-price {
  font-size: 20px;
  margin-bottom: 20px;
}
/* Estilos para los boton */

.product-details-button {
  padding: 10px 20px;
  font-size: 16px;
  padding: 8px 16px;
  margin: 8px auto;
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

.product-details-button:hover,
.product-details-button.btn:active {
  background-color: rgb(85, 85, 85);
  color: black;
  outline: none;
}

.product-details-button:focus{
  outline: none;
  box-shadow: none;
  text-decoration: none;
}

/*Filter bar*/
.btn-outline-primary {
  --bs-btn-color: #000000;
  --bs-btn-border-color: #000000;
  --bs-btn-hover-color: #fff;
  --bs-btn-hover-bg: #efefef;
  --bs-btn-hover-border-color: #000000;
  --bs-btn-focus-shadow-rgb: 13,110,253;
  --bs-btn-active-color: #fff;
  --bs-btn-active-bg: #000000;
  --bs-btn-active-border-color: #000000;
  --bs-btn-active-shadow: inset 0 3px 5px rgba(0, 0, 0, .125);
  --bs-btn-disabled-color: #000000;
  --bs-btn-disabled-bg: transparent;
  --bs-btn-disabled-border-color: #000000;
  --bs-gradient: none;
}

@media (max-width: 768px) {
  .btn-group {
    display: flex;
    flex-direction: column;
    align-items: stretch;
    border-radius: 8px;

    padding: 10px;
    width: 100%;
  }

}

### **Products.jsx**
import airPodsImage from "../../assets/productos/airpods.jpg";
import appleTVImage from "../../assets/productos/appletv.jpg";
import appleWatchImage from "../../assets/productos/applewatch.jpg";
import ipadAirImage from "../../assets/productos/ipad-air.jpg";
import iPhoneImage from "../../assets/productos/iphone-14-pro.jpg";
import macProImage from "../../assets/productos/macbookpro.jpg";

const products = [
  {
    id: "1",
    name: "iPhone 13 Pro Max",
    image: iPhoneImage,
    description: "Combina un elegante diseño con un potente rendimiento.",
    price: 999,
    category: "iPhone"
  },
  {
    id: "2",
    name: "MacBook Pro",
    image: macProImage,
    description: "Potente y elegante, ideal para profesionales.",
    price: 1999,
    category: "MacBook",
  },
  {
    id: "3",
    name: "iPad Air",
    image: ipadAirImage,
    description: "Versátil, portátil e impresionante pantalla.",
    price: 699,
    category: "iPad Air",
  },
  {
    id: "4",
    name: "Apple Watch Series 7",
    image: appleWatchImage,
    description: "Herramienta de seguimiento de actividad física y salud.",
    price: 500,
    category: "Apple Watch",
  },
  {
    id: "5",
    name: "AirPods Pro",
    image: airPodsImage,
    description: "Sumérgete en un sonido de calidad sin cables.",
    price: 249,
    category: "Airpods Pro",
  },
  {
    id: "6",
    name: "Apple TV",
    image: appleTVImage,
    description: "Disfruta de tus contenidos favoritos con Apple TV.",
    price: 149,
    category: "TV & Home",
  },
];

export default products;

### **ProductsDetails.jsx**
import airPodsImage from "../../assets/productos/airpods.jpg";
import appleTVImage from "../../assets/productos/appletv.jpg";
import appleWatchImage from "../../assets/productos/applewatch.jpg";
import ipadAirImage from "../../assets/productos/ipad-air.jpg";
import iPhoneImage from "../../assets/productos/iphone-14-pro.jpg";
import macProImage from "../../assets/productos/macbookpro.jpg";

const products = [
  {
    id: "1",
    name: "iPhone 13 Pro Max",
    image: iPhoneImage,
    description: `El iPhone 13 Pro Max es el modelo más avanzado de la última
    generación de iPhones. Con una potente cámara triple, un rendimiento
    excepcional y una pantalla Super Retina XDR, ofrece una experiencia
    incomparable en un smartphone`,
    price: 999,
    category: "iPhone",
  },
  {
    id: "2",
    name: "MacBook Pro",
    image: macProImage,
    description: `La Mac Pro es una potente estación de trabajo diseñada para
    profesionales creativos y técnicos. Con un rendimiento excepcional y
    una capacidad de personalización sin igual, es ideal para tareas de
    diseño, edición de video, desarrollo de software y más.`,
    price: 1999,
    category: "MacBook",
  },
  {
    id: "3",
    name: "iPad Air",
    image: ipadAirImage,
    description: `El iPad Air combina potencia y versatilidad en un diseño delgado y ligero.
    Con su impresionante pantalla Liquid Retina y el potente chip A14 Bionic,
    es perfecto para trabajar y jugar en cualquier lugar.`,
    price: 699,
    category: "iPad Air",
  },
  {
    id: "4",
    name: "Apple Watch Series 7",
    image: appleWatchImage,
    description: `El Apple Watch es mucho más que un reloj. Con características como
    monitorización de la salud, seguimiento de actividad y acceso a
    notificaciones, te ayuda a mantenerte conectado y en forma durante
    todo el día.`,
    price: 500,
    category: "Apple Watch",
  },
  {
    id: "5",
    name: "AirPods Pro",
    image: airPodsImage,
    description: `Los AirPods Pro ofrecen un sonido envolvente con cancelación de ruido
    activa para una experiencia auditiva excepcional. Su diseño compacto y
    ergonómico los hace cómodos de usar durante todo el día. Conéctate
    fácilmente a tus dispositivos Apple y disfruta de una calidad de audio
    superior.`,
    price: 249,
    category: "Airpods Pro",
  },
  {
    id: "6",
    name: "Apple TV",
    image: appleTVImage,
    description: `El Apple TV te brinda acceso a una amplia variedad de contenido de
    entretenimiento, desde películas y programas de televisión hasta
    juegos y aplicaciones. Disfruta de una experiencia de visualización
    inmersiva y conéctate con tus plataformas de transmisión favoritas.`,
    price: 149,
    category: "TV & Home",
  },
];

export default products;

### **Contacto.jsx**
/* eslint-disable react-hooks/exhaustive-deps */
import { ErrorMessage, Field, Form, Formik } from "formik";
import { useCallback, useEffect, useState } from "react";
import {
  Form as BootstrapForm,
  Button,
  Col,
  Container,
  Modal,
  Row,
} from "react-bootstrap";
import * as Yup from "yup";

import "./ContactoStyle.css";

const Contacto = () => {
  const [showSuccessModal, setShowSuccessModal] = useState(false);
  const [secondsLeft, setSecondsLeft] = useState(5);

  // Define valores iniciales y esquema de validación Yup para el formulario
  const initialValues = {
    nombre: "",
    apellido: "",
    email: "",
    asunto: "",
  };

  const validationSchema = Yup.object().shape({
    nombre: Yup.string()
      .min(3, "El nombre debe tener al menos 3 letras")
      .required("El nombre es obligatorio"),
    apellido: Yup.string()
      .min(3, "El apellido debe tener al menos 3 letras")
      .required("El apellido es obligatorio"),
    email: Yup.string()
      .email("Correo electrónico no válido")
      .required("El correo electrónico es obligatorio")
      .matches(/@/, 'El correo electrónico debe contener "@"'),
    asunto: Yup.string().required("El mensaje es obligatorio"),
  });
 // Maneja la presentación del modal de éxito después del envío del formulario
  const handleSubmit = (values, { setSubmitting, resetForm }) => {
    setTimeout(() => {
      setSubmitting(false);
      setShowSuccessModal(true);
      startCountdown(); // Iniciar cuenta regresiva al mostrar el modal
      resetForm(); // Restablecer los valores del formulario
    }, 400);
  };
  // Maneja el cierre del modal de éxito
  const handleCloseSuccessModal = () => {
    setShowSuccessModal(false);
    setSecondsLeft(5);
  };
 // Inicia una cuenta regresiva al mostrar el modal de éxito
  const startCountdown = useCallback(() => {
    let seconds = 5;
    const countdownInterval = setInterval(() => {
      seconds--;
      setSecondsLeft(seconds);
      if (seconds === 0) {
        clearInterval(countdownInterval);
        handleCloseSuccessModal();
      }
    }, 1000);
  });
  // Efecto para iniciar la cuenta regresiva cuando se muestra el modal

  useEffect(() => {
    if (showSuccessModal) {
      startCountdown();
    }
  }, [showSuccessModal, startCountdown]);

  return (
    <Container className="contact-container">
      <Formik
        initialValues={initialValues}
        validationSchema={validationSchema} // Utiliza el esquema Yup
        onSubmit={handleSubmit}
      >
        {({ isSubmitting }) => (
          <Form className="btn-form">
            <h2 className="text-center">Contacto</h2>
            <Row className="gx-4">
              <Col md={6}>
                <BootstrapForm.Group className="mb-3">
                  <BootstrapForm.Label>Nombre</BootstrapForm.Label>
                  <Field
                    type="text"
                    name="nombre"
                    className="form-control"
                    placeholder="Ingresa tu nombre"
                  />
                  <ErrorMessage
                    name="nombre"
                    component="div"
                    className="text-danger"
                  />
                </BootstrapForm.Group>
              </Col>
              <Col md={6}>
                <BootstrapForm.Group className="mb-3">
                  <BootstrapForm.Label>Apellido</BootstrapForm.Label>
                  <Field
                    type="text"
                    name="apellido"
                    className="form-control"
                    placeholder="Ingresa tu apellido"
                  />
                  <ErrorMessage
                    name="apellido"
                    component="div"
                    className="text-danger"
                  />
                </BootstrapForm.Group>
              </Col>
              <Col xs={12}>
                <BootstrapForm.Group className="mb-3">
                  <BootstrapForm.Label>Email</BootstrapForm.Label>
                  <Field
                    type="email"
                    name="email"
                    className="form-control"
                    placeholder="Ingresa tu email"
                  />
                  <ErrorMessage
                    name="email"
                    component="div"
                    className="text-danger"
                  />
                </BootstrapForm.Group>
              </Col>
              <Col xs={12}>
                <BootstrapForm.Group className="mb-3">
                  <BootstrapForm.Label>Mensaje</BootstrapForm.Label>
                  <Field
                    as="textarea"
                    name="asunto"
                    rows={3}
                    className="form-control"
                    placeholder="Escribe tu mensaje"
                  />
                  <ErrorMessage
                    name="asunto"
                    component="div"
                    className="text-danger"
                  />
                </BootstrapForm.Group>
              </Col>
            </Row>
            <Button
              variant="primary"
              size="lg"
              className="button-submit"
              type="submit"
              disabled={isSubmitting}
            >
              {isSubmitting ? "Enviando..." : "Enviar"}
            </Button>
          </Form>
        )}
      </Formik>

      {/* Modal de éxito */}
      <Modal show={showSuccessModal} onHide={handleCloseSuccessModal} centered>
        <Modal.Header closeButton>
          <Modal.Title>¡Formulario enviado con éxito!</Modal.Title>
        </Modal.Header>
        <Modal.Body>Tu formulario se ha enviado correctamente.</Modal.Body>
        <Modal.Footer className="btn-footer-modal">
          <Button
            variant="primary"
            className="button-submit"
            onClick={handleCloseSuccessModal}
          >
            Cerrar ({secondsLeft} segundos)
          </Button>
        </Modal.Footer>
      </Modal>
    </Container>
  );
};

export default Contacto;

### **ContactoStyle.css**
@import url("https://fonts.googleapis.com/css2?family=Poppins:wght@100;200;300;400;500;600;700;800;900&display=swap");

.contact-container {
  margin-top: 40px;
  padding: 20px;
  border: none;
  color: black;
  background-color: gray;
  margin-top: 110px;
  margin-bottom: 110px;
  font-family: "Poppins", sans-serif;
  border-radius: 20px;
}
.form {
  color: black;
  width: 100%;
  font-family: "Poppins", sans-serif;
  background-color: gray;

}

.form-group {
  margin-bottom: 20px;
  font-family: "Poppins", sans-serif;
}

.form-label {
  font-weight: bold;
  margin-top: 20px;
  font-size: 16px;
  font-family: "Poppins", sans-serif;
}

.form-control {
  border-radius: 5px;
}

/* Estilo para el botón de Pagar */
.btn-form .btn-primary .button-submit  {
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
.btn-form .btn-primary .button-submit:hover,
.btn-form .btn-primary .button-submit:active,
.btn-form .btn-primary .button-submit:focus {
  background-color: rgb(85, 85, 85);
  color: black;
  font-weight: 500;
  transition: all 0.4s ease-in-out;
  border: none;
  outline: none;
  box-shadow: none;
  text-decoration: none;
}
/*Btn modal footer*/
.btn-primary {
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

.btn-footer-modal .btn-primary:hover,
.btn-footer-modal .btn-primary:active,
.btn-footer-modal .btn-primary:focus {
  background-color: rgb(85, 85, 85);
  color: black;
  font-weight: 500;
  transition: all 0.4s ease-in-out;
  border: none;
  outline: none;
  box-shadow: none;
  text-decoration: none;
}

