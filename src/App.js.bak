import React, { useState } from "react";

function App() {

  const [usuarios, setUsuarios] = useState([]);
  const [nombre, setNombre] = useState("");
  const [email, setEmail] = useState("");

  const [comercios] = useState([
    { id: 1, nombre: "Tienda Don Juan", categoria: "Alimentos" },
    { id: 2, nombre: "Moda Express", categoria: "Ropa" },
    { id: 3, nombre: "TecnoPlus", categoria: "Tecnología" }
  ]);

  const registrarUsuario = () => {
    if (nombre === "" || email === "") {
      alert("Todos los campos son obligatorios");
      return;
    }

    const nuevoUsuario = {
      id: usuarios.length + 1,
      nombre,
      email
    };

    setUsuarios([...usuarios, nuevoUsuario]);
    setNombre("");
    setEmail("");
  };

  return (
    <div style={{ padding: "20px" }}>
      <h1>CityMall</h1>

      <h2>Registro de Usuarios</h2>

      <input
        type="text"
        placeholder="Nombre"
        value={nombre}
        onChange={(e) => setNombre(e.target.value)}
      />

      <input
        type="email"
        placeholder="Correo"
        value={email}
        onChange={(e) => setEmail(e.target.value)}
      />

      <button onClick={registrarUsuario}>
        Registrarse
      </button>

      <h3>Usuarios Registrados</h3>
      <ul>
        {usuarios.map((user) => (
          <li key={user.id}>
            {user.nombre} - {user.email}
          </li>
        ))}
      </ul>

      <h2>Comercios Aliados</h2>
      <ul>
        {comercios.map((c) => (
          <li key={c.id}>
            {c.nombre} - {c.categoria}
          </li>
        ))}
      </ul>
    </div>
  );
}

export default App;