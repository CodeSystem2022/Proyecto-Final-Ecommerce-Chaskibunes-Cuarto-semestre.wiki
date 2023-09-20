# Aquí se encuentra el codigo de los modelos para que se puedan almacenar los datos del usuario al momento de registrarse en la base de datos y poder iniciar sesión, poder crear la orden de compra y guardar los productos en la base de datos.

### **Order.js**

const mongoose = require('mongoose');
const { Schema } = mongoose;

const orderSchema = new Schema({
  firstName: {
    type: String,
    required: true,
  },
  lastName: {
    type: String,
    required: true,
  },
  email: {
    type: String,
    required: true,
  },
  shippingAddress: {
    type: String,
    required: true,
  },
  phone: {
    type: String,
    required: true,
  },
  totalAmount: {
    type: Number,
    required: true,
  },
  stripeTokenId: {
    type: String,
    required: true,
  },
  paymentStatus: {
    type: String,
    enum: ['Pending', 'Paid', 'Failed'],
    default: 'Pending',
  },
  
}, {
  timestamps: true,
});

const Order = mongoose.model('Order', orderSchema);

module.exports = Order;

### **PurchaseProduct.js**

const mongoose = require("mongoose");
const Schema = mongoose.Schema;

const purchasedProductSchema = new Schema({
  name: {
    type: String,
    required: true,
  },
  description: {
    type: String,
    required: true,
  },
  quantity: {
    type: Number,
    required: true,
  },
  image: {
    type: String,
    required: false,
  },
  createdAt: {
    type: Date,
    default: Date.now,
  },
});

const PurchasedProduct = mongoose.model(
  "PurchasedProduct",
  purchasedProductSchema
);

module.exports = PurchasedProduct;

### **User.js**
/* eslint-disable no-undef */
const {model, Schema} = require("mongoose");
const mongoose = require("mongoose");


const UsuarioSchema = new Schema({
  nombre: {
    type: String,
    required: true,
    trim: true, // Elimina espacios en blanco al principio y al final
  },
  email: {
    type: String,
    required: true,
    unique: true, // El correo electrónico debe ser único en la base de datos
    trim: true,
    lowercase: true, // Guardar el correo electrónico en minúsculas
  },
  password: {
    type: String,
    required: true,
  },
  createdAt: {
    type: Date,
    default: Date.now,
  },
})

module.exports = mongoose.model("Usuario", UsuarioSchema);