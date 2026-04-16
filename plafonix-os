import React, { useState } from "react";
import Calculadora from "./Calculadora";
import Clientes from "./Clientes";
import "./App.css";

export default function App() {
  const [vista, setVista] = useState("menu");

  return (
    <div className="app-container">
      
      {vista === "menu" && (
        <div className="menu">
          <h1>PLAFONIX OS</h1>
          <p>Sistema de cotización y control</p>

          <button onClick={() => setVista("calculadora")}>
            🧱 Calculadora
          </button>

          <button onClick={() => setVista("clientes")}>
            👤 Clientes
          </button>
        </div>
      )}

      {vista === "calculadora" && (
        <div>
          <button onClick={() => setVista("menu")}>⬅ Volver</button>
          <Calculadora />
        </div>
      )}

      {vista === "clientes" && (
        <div>
          <button onClick={() => setVista("menu")}>⬅ Volver</button>
          <Clientes />
        </div>
      )}

    </div>
  );
}
