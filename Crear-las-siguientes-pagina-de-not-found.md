# Aquí se encuentra el codigo de la pagina de notfound 

### **NotFoundPage.jsx**
import { Button, Container } from 'react-bootstrap';
import { Link } from 'react-router-dom';
import './NotFoundStyle.css';

const NotFoundPage = () => {
  return (
    <Container
      className="d-flex flex-column align-items-center container-styles"
    >
      <h1>404 - Página no encontrada</h1>
      <p>Lo sentimos, la página que buscas no esta disponible si no inicias sesión o realizas una compra.</p>
      <Link to="/" className="text-decoration-none btn-not-found">
        <Button variant="primary" className="button-submit">Volver al Inicio</Button>
      </Link>
    </Container>
  );
};

export default NotFoundPage;

### **NotFoundStyle.css**
/* Estilo para el botón de Pagar */
.btn-not-found .button-submit {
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
.btn-not-found .button-submit:hover,
.btn-not-found .button-submit:active,
.btn-not-found .button-submit:focus {
  background-color: rgb(85, 85, 85);
  color: black;
  font-weight: 500;
  transition: all 0.4s ease-in-out;
  border: none;
  outline: none;
  box-shadow: none;
  text-decoration: none;
}
.container-styles{
    margin-top: 20%;
    margin-bottom: 20%;
    background-color: white;
    box-shadow: 0px 0px 10px rgba(0, 0, 0, 0.2);
    padding: 20px;
    text-align: center;
    border-radius: 10px;
}
