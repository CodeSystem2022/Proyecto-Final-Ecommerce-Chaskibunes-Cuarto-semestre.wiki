# Aquí se encuentra los codigo de los controladores que utilizamos para el funcionamiento de las rutas donde se obtiene los datos de registro de usuario, login, el usuario y el procesador de pago Stripe.

### **getUserById.js**

const Usuario = require("../models/User");

const getUserById = async (req, res) => {
  // Extraer la ID del usuario desde el objeto 'req.user'
  const { id } = req.user;
  // Verificar si la ID tiene una longitud válida (en este caso, 24 caracteres)
  if (id.length === 24) {
    // Buscar un usuario por su ID en la base de datos
    Usuario.findById(id).then((usuario) => {
      if (!usuario) {
        // Si no se encuentra ningún usuario con esa ID, responder con un mensaje
        return res.json({
          message: "No se encontro ningun usuario con esa ID",
        });
      } else {
        // Si se encuentra el usuario, extraer información sensible y responder con el resto de los datos
        const { _id, contraseña, __v, ...resto } = usuario._doc;
        res.json(resto);
      }
    });
  } else {
    // Si la ID no tiene la longitud esperada, responder con un mensaje de error
    res.json({ message: "Estas enviando una contraseña incorrecta" });
  }
};

module.exports = getUserById;

### **login.js**

const bcrypt = require("bcrypt");
const Usuario = require("../models/User");
const jwt = require("jsonwebtoken");
const secret = process.env.JWT_SECRET; // Obtener la clave secreta JWT desde las variables de entorno

const login = async (req, res) => {
  // Extraer el email y la contraseña del cuerpo de la solicitud (req.body)
  const { email, password } = req.body;
  // Buscar un usuario en la base de datos por su dirección de correo electrónico
  Usuario.findOne({ email }).then((usuario) => {
    if (!usuario) {
      // Si no se encuentra un usuario con el correo proporcionado, responder con un mensaje de error
      return res.json({ message: "Correo no registrado" });
    }
    // Comparar la contraseña proporcionada con la contraseña almacenada en la base de datos
    bcrypt.compare(password, usuario.password).then((esCorrecta) => {
      if (esCorrecta) {
        // Si la contraseña es correcta, extraer el ID y el nombre del usuario
        const { id, nombre } = usuario;
        // Crear un objeto de datos que se utilizará para firmar el token JWT
        const data = {
          id,
          nombre,
        };
        // Generar un token JWT firmado con la clave secreta y configurar su tiempo de expiración (24 horas)
        const token = jwt.sign(data, secret, {
          expiresIn: 86400 /* 24hs */,
        });
        // Responder con un mensaje de éxito y los datos del usuario junto con el token JWT
        res.status(200).json({
          message: "Usuario logeado correctamente",
          usuario: {
            id,
            nombre,
            token,
          },
        });
      } else {
        // Si la contraseña no es correcta, responder con un mensaje de error
        res.json({ message: "Contraseña incorrecta" });
      }
    });
  });
};

module.exports = login;

### **register.js**

const bcrypt = require("bcrypt");
const Usuario = require("../models/User.js");

const register = async (req, res) => {
  // Extraer el nombre, email y contraseña del cuerpo de la solicitud (req.body)
  const { nombre, email, password } = req.body;

  // Verifica si el usuario ya existe
  const existingUser = await Usuario.findOne({ email });
  if (existingUser) {
    // Si ya existe un usuario con el mismo correo electrónico, responder con un mensaje de error
    return res.json({ message: "El correo electrónico ya está registrado" });
  } else if (!nombre || !email || !password) {
    // Si falta alguno de los campos obligatorios (nombre, email, contraseña), responder con un mensaje de error
    return res.json("Falta el nombre / email / password");
  } else {
    // Si no hay un usuario existente con el mismo correo y se proporcionan todos los campos requeridos, procedemos con el registro

    // Generar un hash de la contraseña proporcionada con bcrypt (con una sal de 10 rondas)
    bcrypt.hash(password, 10, (error, passwordHasheada) => {
      if (error)
        // Si hay un error en el proceso de hashing, responder con un mensaje de error
        res.json({
          error,
        });
      else {
        // Crear un nuevo objeto de usuario con la contraseña hasheada
        const nuevoUsuario = new Usuario({
          nombre,
          email,
          password: passwordHasheada,
        });
        // Guardar el nuevo usuario en la base de datos
        nuevoUsuario
          .save()
          .then((usuario) => {
            // Si el usuario se guarda con éxito, responder con un mensaje de éxito y los datos del usuario registrado
            res.json({ message: "Usuario creado correctamente", usuario });
          })
          // Si ocurre un error al guardar el usuario, imprimir el error en la consola
          .catch((error) => console.error(error));
      }
    });
  }
};
module.exports = register;

### **stripe.js**
const stripe = require("stripe")(process.env.STRIPE_SECRET_KEY);
const Order = require("../models/Order");
const userId = require("../models/User");
const PurchasedProduct = require("../models/PurchaseProduct");
require("dotenv").config();

// Controlador para procesar el pago con Stripe
exports.processPayment = async (req, res) => {
  try {
    const {
      firstName,
      lastName,
      email,
      shippingAddress,
      phone,
      stripeTokenId,
      totalAmount,
      cart,
    } = req.body;


    // Crear una orden en la base de datos
    const order = new Order({
      firstName,
      lastName,
      email,
      shippingAddress,
      phone,
      stripeTokenId,
      totalAmount,
    });

    // Crear un array para almacenar los productos comprados
    const purchasedProducts = [];

    // Iterar a través del carrito del cliente y guardar los detalles de los productos
    for (const cartItem of cart) {
      const { name, description, quantity, image} = cartItem;
      const purchasedProduct = new PurchasedProduct({
        name,
        image,
        description,
        quantity,
      });
      purchasedProducts.push(purchasedProduct);
    }

    // Asignar los productos comprados a la orden
    order.products = purchasedProducts;

    // Guardar la orden y los productos comprados en la base de datos
    await Promise.all([order.save(), ...purchasedProducts.map(product => product.save())]);

    // Realizar el cargo en Stripe
    const charge = await stripe.charges.create({
      amount: totalAmount * 100,
      currency: "USD",
      source: stripeTokenId,
      description: "Descripción del cargo",
      metadata: {
        orderId: order._id.toString(),
      },
    });

    // Verificar si el pago se realizó con éxito
    if (charge.status === "succeeded") {
      // Redirige al usuario a la página de confirmación
      res.json({ success: true, confirmationUrl: "/confirmacion" });
    } else {
      // Si el pago falla, puedes manejarlo de acuerdo a tus necesidades
      res.json({ error: "Error en el pago." });
    }
  } catch (error) {
    console.error("Error al procesar el pago:", error);
    res.json({ error: "Error al procesar el pago." });
  }
};

