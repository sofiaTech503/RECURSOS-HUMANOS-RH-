# 🧍‍♂️ MÓDULO 4 — RECURSOS HUMANOS (RH)

📂 Estrutura de pastas no backend:

backend/
├── models/
│   └── rhModel.js
├── controllers/
│   └── rhController.js
├── routes/
│   └── rhRoutes.js
└── server.js

🔹 1. Banco de Dados (MySQL)

Crie estas tabelas no seu banco erp_db:

-- Tabela de cargos
CREATE TABLE IF NOT EXISTS cargos (
  id INT AUTO_INCREMENT PRIMARY KEY,
  nome VARCHAR(100) NOT NULL,
  salario_base DECIMAL(10,2)
);

-- Tabela de colaboradores
CREATE TABLE IF NOT EXISTS colaboradores (
  id INT AUTO_INCREMENT PRIMARY KEY,
  nome VARCHAR(100) NOT NULL,
  cargo_id INT,
  data_admissao DATE,
  FOREIGN KEY (cargo_id) REFERENCES cargos(id)
);

-- Tabela de folha de pagamento
CREATE TABLE IF NOT EXISTS folha_pagamento (
  id INT AUTO_INCREMENT PRIMARY KEY,
  colaborador_id INT,
  mes_referencia VARCHAR(20),
  salario DECIMAL(10,2),
  descontos DECIMAL(10,2),
  liquido DECIMAL(10,2),
  FOREIGN KEY (colaborador_id) REFERENCES colaboradores(id)
);

🔹 2. models/rhModel.js
import db from "../config/db.js";

// Cargos
export const getCargos = async () => {
  const [rows] = await db.query("SELECT * FROM cargos");
  return rows;
};

// Colaboradores
export const getColaboradores = async () => {
  const [rows] = await db.query(`
    SELECT c.id, c.nome, c.data_admissao, ca.nome AS cargo, ca.salario_base
    FROM colaboradores c
    LEFT JOIN cargos ca ON c.cargo_id = ca.id
  `);
  return rows;
};

// Folha de Pagamento
export const getFolha = async () => {
  const [rows] = await db.query(`
    SELECT f.id, co.nome AS colaborador, f.mes_referencia, f.salario, f.descontos, f.liquido
    FROM folha_pagamento f
    JOIN colaboradores co ON f.colaborador_id = co.id
  `);
  return rows;
};

🔹 3. controllers/rhController.js
import * as RH from "../models/rhModel.js";

export const listarCargos = async (req, res) => {
  try {
    const data = await RH.getCargos();
    res.json(data);
  } catch (err) {
    res.status(500).json({ message: "Erro ao listar cargos", err });
  }
};

export const listarColaboradores = async (req, res) => {
  try {
    const data = await RH.getColaboradores();
    res.json(data);
  } catch (err) {
    res.status(500).json({ message: "Erro ao listar colaboradores", err });
  }
};

export const listarFolha = async (req, res) => {
  try {
    const data = await RH.getFolha();
    res.json(data);
  } catch (err) {
    res.status(500).json({ message: "Erro ao listar folha de pagamento", err });
  }
};

🔹 4. routes/rhRoutes.js
import express from "express";
import { listarCargos, listarColaboradores, listarFolha } from "../controllers/rhController.js";

const router = express.Router();

router.get("/cargos", listarCargos);
router.get("/colaboradores", listarColaboradores);
router.get("/folha", listarFolha);

export default router;

🔹 5. server.js

Adicione a rota:

import rhRoutes from "./routes/rhRoutes.js";
app.use("/api/rh", rhRoutes);

🔹 6. Frontend — RhDashboard.jsx
import React, { useEffect, useState } from "react";
import axios from "axios";

export default function RhDashboard() {
  const [colaboradores, setColaboradores] = useState([]);
  const [folha, setFolha] = useState([]);

  useEffect(() => {
    axios.get("http://localhost:5000/api/rh/colaboradores")
      .then(res => setColaboradores(res.data))
      .catch(err => console.error("Erro ao buscar colaboradores:", err));

    axios.get("http://localhost:5000/api/rh/folha")
      .then(res => setFolha(res.data))
      .catch(err => console.error("Erro ao buscar folha:", err));
  }, []);

  return (
    <section>
      <h2>👔 Recursos Humanos</h2>

      <h3>Colaboradores</h3>
      <table border="1" cellPadding="5" width="100%">
        <thead>
          <tr>
            <th>Nome</th>
            <th>Cargo</th>
            <th>Salário Base</th>
            <th>Admissão</th>
          </tr>
        </thead>
        <tbody>
          {colaboradores.map(c => (
            <tr key={c.id}>
              <td>{c.nome}</td>
              <td>{c.cargo}</td>
              <td>R$ {c.salario_base?.toFixed(2)}</td>
              <td>{new Date(c.data_admissao).toLocaleDateString()}</td>
            </tr>
          ))}
        </tbody>
      </table>

      <h3 style={{ marginTop: 20 }}>Folha de Pagamento</h3>
      <table border="1" cellPadding="5" width="100%">
        <thead>
          <tr>
            <th>Colaborador</th>
            <th>Mês</th>
            <th>Salário</th>
            <th>Descontos</th>
            <th>Líquido</th>
          </tr>
        </thead>
        <tbody>
          {folha.map(f => (
            <tr key={f.id}>
              <td>{f.colaborador}</td>
              <td>{f.mes_referencia}</td>
              <td>R$ {f.salario?.toFixed(2)}</td>
              <td>R$ {f.descontos?.toFixed(2)}</td>
              <td>R$ {f.liquido?.toFixed(2)}</td>
            </tr>
          ))}
        </tbody>
      </table>
    </section>
  );
}

🔹 7. Integração no menu do ERP

No seu menu React principal (Sidebar ou NavBar), adicione:

<li><a href="/rh">Recursos Humanos</a></li>


E no App.jsx:

import RhDashboard from "./pages/RhDashboard";
<Route path="/rh" element={<RhDashboard />} />


✅ Resultado final:

Página com colaboradores + cargos + folha de pagamento;

Dados vindo direto do banco MySQL via API Node.js;

Layout no mesmo padrão dos módulos anteriores.
