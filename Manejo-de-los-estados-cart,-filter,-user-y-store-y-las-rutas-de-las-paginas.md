# Aquí se encuentras los codigos de redux para el manejo de los estados en el carrito, en el filtro y el usuario, ademas las rutas de las paginas.

### **CartReducer.js**
import { createSlice } from "@reduxjs/toolkit";

// Obtener el estado inicial del carrito desde el local storage o un array vacío
const initialCartState = JSON.parse(localStorage.getItem("cart")) || [];

const cartSlice = createSlice({
  name: "cart",
  initialState: initialCartState,
  reducers: {
    addToCart: (state, action) => {
      const product = action.payload;
      const existingProduct = state.find((item) => item.id === product.id);

      if (existingProduct) {
        existingProduct.quantity += 1;
      } else {
        state.push({
          ...product,
          quantity: 1,
          nombre: product.nombre,
          imagen: product.imagen,
        });
      }
      localStorage.setItem("cart", JSON.stringify(state));
    },
    removeFromCart: (state, action) => {
      const productId = action.payload;
      return state.filter((item) => item.id !== productId);
    },
    adjustQuantity: (state, action) => {
      const { id, change } = action.payload;
      const product = state.find((item) => item.id === id);

      if (product) {
        const newQuantity = product.quantity + change;

        if (newQuantity === 0) {
          return state.filter((item) => item.id !== id);
        }

        if (newQuantity < 0) {
          return state; // No realizar cambios en el estado
        }

        product.quantity = newQuantity;
      }

      localStorage.setItem("cart", JSON.stringify(state));
    },
    clearCart: () => {
      localStorage.removeItem("cart");
      return [];
    },
    closeCart: (state) => {
      state.isOpen = false; // Cierra el carrito
    },
  },
});

export const { addToCart, removeFromCart, adjustQuantity, clearCart, closeCart } =
  cartSlice.actions;

// Agrega la función getTotalItemsInCart aquí
export const getTotalItemsInCart = (cart) => {
  return cart.reduce((total, product) => total + product.quantity, 0);
};

// Agrega la función getTotalPrice aquí
export const getTotalPrice = (cart) => {
  return cart.reduce(
    (total, product) => total + product.price * product.quantity,
    0
  );
};

export default cartSlice.reducer;

### **FilterSlice.js**
import { createSlice } from '@reduxjs/toolkit';

const filterSlice = createSlice({
  name: 'filter',
  initialState: {
    activeFilter: 'all',
  },
  reducers: {
    setActiveFilter: (state, action) => {
      state.activeFilter = action.payload;
    },
  },
});

export const { setActiveFilter } = filterSlice.actions;
export const selectActiveFilter = (state) => state.filter.activeFilter;

export default filterSlice.reducer;

### **UserSlice.js**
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

### **Store.js**
import { configureStore } from '@reduxjs/toolkit';
import filterSlice from './FilterSlice';
import cartReducer from './cartReducer';
import userSlice from './userSlice';

const store = configureStore({
  reducer: {
    cart: cartReducer,
    filter: filterSlice,
    user: userSlice,
  },
});


export default store;

### **Routes.jsx**
/* eslint-disable no-undef */
/* eslint-disable react/prop-types */
/* eslint-disable react-hooks/exhaustive-deps */

import { useEffect } from "react";
import { useDispatch, useSelector } from "react-redux";
import {
  BrowserRouter,
  Navigate,
  Routes as ReactDomRoutes,
  Route,
} from "react-router-dom";
import { ToastContainer } from "react-toastify";
import "react-toastify/dist/ReactToastify.css";
import About from "../Pages/About/SobreNostros";
import CheckoutPage from "../Pages/CheckoutPage/CheckoutPage";
import Contacto from "../Pages/Contacto/Contacto";
import Inicio from "../Pages/Inicio/Inicio";
import LoginPage from "../Pages/Login/Login";
import NotFoundPage from "../Pages/NotFound/NotFoundPage";
import Profile from "../Pages/Perfil/Perfil";
import ProductDetails from "../Pages/Productos/ProductDetails";
import Productos from "../Pages/Productos/Productos";
import RegistroPage from "../Pages/Register/Register";
import ConfirmationPage from "../Pages/confirmation/confirmation";
import UserProfile from "../components/Auth/UserProfile";
import Footer from "../components/Footer/Footer";
import NavComponent from "../components/Header/NavComponent";
import { setAuthenticated } from "../reducer/userSlice.js";

const Routes = () => {
  const cart = useSelector((state) => state.cart);
  // Definición de rutas protegidas y públicas
  const PrivateRoute = ({ element }) => {
    const isAuthenticated = useSelector((state) => state.user.isAuthenticated);
    return isAuthenticated ? element : <Navigate to="/NotFound" />;
  };
  const PaymentProtectedRoute = ({ element }) => {
    const isAuthenticated = useSelector((state) => state.user.isAuthenticated);
    return isAuthenticated ? element : <Navigate to="/NotFound" />;
  };

  const PublicRoute = ({ element }) => {
    const isAuthenticated = useSelector((state) => state.user.isAuthenticated);

    // Redirige al perfil si el usuario está autenticado y trata de acceder a la página de registro o inicio de sesión.
    if (isAuthenticated && (LoginPage || RegistroPage)) {
      return <Navigate to="/perfil" />;
    }

    return element; // Devolver el elemento sin un componente <Route> envolvente.
  };

  const dispatch = useDispatch();

  // Verifica si existe un token en el almacenamiento local al cargar la página
  useEffect(() => {
    const token = localStorage.getItem("token");
    if (token) {
      // Establecer la autenticación si hay un token
      dispatch(
        setAuthenticated({
          isAuthenticated: true,
        })
      );
    }
  }, [dispatch]);
  const checkSessionStorageToken = () => {
    // Obtener el token y nombre de usuario almacenados en el sessionStorage
    const storedToken = sessionStorage.getItem("token");
    const storedNombre = sessionStorage.getItem("nombre");
    /* Si se encuentran tanto el token como el nombre de usuario en el sessionStorage,establecer la
    autenticación del usuario con esta información.*/
    if (storedToken && storedNombre) {
      dispatch(
        setAuthenticated({
          isAuthenticated: true,
          userName: storedNombre,
        })
      );
    }
  };

  // Llama a la función de verificación cuando se carga la página
  useEffect(() => {
    checkSessionStorageToken();
  }, []);

  return (
    <BrowserRouter>
      <layout>
        <NavComponent />
        <ReactDomRoutes>
          <Route path="/" element={<Inicio />} />
          <Route path="/inicio" element={<Inicio />} />
          <Route path="/sobre-nosotros" element={<About />} />
          <Route path="/productos" element={<Productos />} />
          <Route path="/productos/:productId" element={<ProductDetails />} />
          <Route path="/contacto" element={<Contacto />} />
          <Route
            path="/login"
            element={<PublicRoute path="/login" element={<LoginPage />} />}
          />
          <Route
            path="/registro"
            element={
              <PublicRoute path="/register" element={<RegistroPage />} />
            }
          />
          <Route path="/user-profile" element={<UserProfile />} />
          <Route
            path="/perfil"
            element={<PrivateRoute element={<Profile />} />}
          />
          <Route
            path="/checkout"
            element={
              cart.length > 0 ? (
                <PrivateRoute element={<CheckoutPage />} />
              ) : (
                <Navigate to="/productos" />
              )
            }
          />
          <Route
            path="/confirmacion"
            element={<PaymentProtectedRoute element={<ConfirmationPage />} />}
          />

          <Route
            path="/NotFound"
            element={
              <PublicRoute path="/register" element={<NotFoundPage />} />
            }
          />
        </ReactDomRoutes>
        <ToastContainer />
        <Footer />
      </layout>
    </BrowserRouter>
  );
};

export default Routes;

