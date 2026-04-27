<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SaveBand - Historial Médico</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
            background: #f9fafb;
            color: #1f2937;
            line-height: 1.6;
            font-size: 15px;
        }

        .container {
            max-width: 900px;
            margin: 0 auto;
            padding: 0 24px;
            min-height: 100vh;
        }

        .header {
            padding: 48px 0 32px;
            text-align: center;
            border-bottom: 1px solid #e5e7eb;
            margin-bottom: 48px;
        }

        .logo {
            font-size: 28px;
            font-weight: 700;
            color: #1e40af;
            letter-spacing: -0.025em;
            margin-bottom: 8px;
        }

        .subtitle {
            color: #6b7280;
            font-size: 16px;
            font-weight: 400;
        }

        .main-title {
            font-size: 32px;
            font-weight: 600;
            color: #111827;
            margin-bottom: 8px;
            letter-spacing: -0.015em;
        }

        .content {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 32px;
            margin-bottom: 64px;
        }

        .card {
            background: white;
            border: 1px solid #e5e7eb;
            border-radius: 12px;
            padding: 32px;
            box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
        }

        .card-title {
            font-size: 18px;
            font-weight: 600;
            color: #1e40af;
            margin-bottom: 24px;
            padding-bottom: 12px;
            border-bottom: 2px solid #eff6ff;
            letter-spacing: -0.01em;
        }

        .data-row {
            display: flex;
            justify-content: space-between;
            align-items: flex-start;
            padding: 16px 0;
            border-bottom: 1px solid #f3f4f6;
            gap: 16px;
        }

        .data-row:last-child {
            border-bottom: none;
        }

        .label {
            color: #6b7280;
            font-weight: 500;
            font-size: 14px;
            min-width: 140px;
            flex-shrink: 0;
        }

        .input-group {
            flex: 1;
            min-width: 0;
        }

        input, textarea, select {
            width: 100%;
            padding: 10px 12px;
            border: 1px solid #d1d5db;
            border-radius: 8px;
            font-size: 15px;
            font-family: inherit;
            background: #fafbfc;
            transition: all 0.2s ease;
            line-height: 1.4;
        }

        input:focus, textarea:focus, select:focus {
            outline: none;
            border-color: #1e40af;
            background: white;
            box-shadow: 0 0 0 3px rgba(30, 64, 175, 0.1);
        }

        textarea {
            resize: vertical;
            min-height: 80px;
            font-size: 14px;
        }

        select {
            cursor: pointer;
            background-image: url("data:image/svg+xml,%3csvg xmlns='http://www.w3.org/2000/svg' fill='none' viewBox='0 0 20 20'%3e%3cpath stroke='%236b7280' stroke-linecap='round' stroke-linejoin='round' stroke-width='1.5' d='m6 8 4 4 4-4'/%3e%3c/svg%3e");
            background-position: right 12px center;
            background-repeat: no-repeat;
            background-size: 16px;
            padding-right: 40px;
            appearance: none;
        }

        .emergency-card {
            grid-column: 1 / -1;
            border-color: #dbeafe;
            background: linear-gradient(135deg, #eff6ff 0%, #f0f9ff 100%);
        }

        .emergency-card .card-title {
            color: #1e40af;
            border-bottom-color: #bfdbfe;
        }

        .print-btn {
            background: #1e40af;
            color: white;
            border: none;
            padding: 12px 24px;
            border-radius: 8px;
            font-size: 15px;
            font-weight: 500;
            cursor: pointer;
            transition: background 0.2s ease;
            margin: 0 auto 24px;
            display: block;
        }

        .print-btn:hover {
            background: #1e3a8a;
        }

        .footer {
            text-align: center;
            padding: 48px 0;
            border-top: 1px solid #e5e7eb;
            color: #6b7280;
            font-size: 14px;
        }

        @media print {
            body { background: white; }
            .header { border-bottom: 2px solid #1e40af; }
            .print-btn { display: none; }
            .footer { display: none; }
        }

        @media (max-width: 768px) {
            .content {
                grid-template-columns: 1fr;
                gap: 24px;
            }
            
            .container {
                padding: 0 20px;
            }
            
            .main-title {
                font-size: 26px;
            }
            
            .card {
                padding: 24px;
            }
            
            .data-row {
                flex-direction: column;
                gap: 8px;
            }
            
            .label {
                min-width: auto;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <header class="header">
            <div class="logo">SaveBand</div>
            <h1 class="subtitle">Datos Medicos Personales</h1>
            <h1 class="main-title">Historial Médico Personal</h1>
        </header>

        <button class="print-btn" onclick="window.print()">🖨️ Imprimir / Guardar PDF</button>

        <div class="content">
            <div class="card">
                <h2 class="card-title">Información Personal</h2>
                
                <div class="data-row">
                    <span class="label">Nombre Completo</span>
                    <div class="input-group">
                        <input type="text" placeholder="Ej: Juan Pérez García">
                    </div>
                </div>
                
                <div class="data-row">
                    <span class="label">Documento</span>
                    <div class="input-group">
                        <input type="text" placeholder="Ej: 12.345.678-9">
                    </div>
                </div>
                
                <div class="data-row">
                    <span class="label">País</span>
                    <div class="input-group">
                        <input type="text" placeholder="Ej: Chile">
                    </div>
                </div>
                
                <div class="data-row">
                    <span class="label">Ciudad</span>
                    <div class="input-group">
                        <input type="text" placeholder="Ej: Santiago">
                    </div>
                </div>
                
                <div class="data-row">
                    <span class="label">Edad</span>
                    <div class="input-group">
                        <input type="text" placeholder="Ej: 34 años">
                    </div>
                </div>
                
                <div class="data-row">
                    <span class="label">Sexo</span>
                    <div class="input-group">
                        <select>
                            <option value="">Seleccionar</option>
                            <option value="masculino">Masculino</option>
                            <option value="femenino">Femenino</option>
                            <option value="otro">Otro</option>
                        </select>
                    </div>
                </div>
            </div>

            <div class="card">
                <h2 class="card-title">Datos Médicos</h2>
                
                <div class="data-row">
                    <span class="label">Tipo de Sangre</span>
                    <div class="input-group">
                        <select>
                            <option value="">Seleccionar</option>
                            <option value="O+">O+</option>
                            <option value="O-">O-</option>
                            <option value="A+">A+</option>
                            <option value="A-">A-</option>
                            <option value="B+">B+</option>
                            <option value="B-">B-</option>
                            <option value="AB+">AB+</option>
                            <option value="AB-">AB-</option>
                        </select>
                    </div>
                </div>
                
                <div class="data-row">
                    <span class="label">Enfermedades</span>
                    <div class="input-group">
                        <textarea placeholder="Ej: Hipertensión, Diabetes..."></textarea>
                    </div>
                </div>
                
                <div class="data-row">
                    <span class="label">Cirugías</span>
                    <div class="input-group">
                        <textarea placeholder="Ej: Apendicectomía (2015)"></textarea>
                    </div>
                </div>
                
                <div class="data-row">
                    <span class="label">Alergias</span>
                    <div class="input-group">
                        <textarea placeholder="Ej: Penicilina, Mariscos..."></textarea>
                    </div>
                </div>
                
                <div class="data-row">
                    <span class="label">Medicamentos</span>
                    <div class="input-group">
                        <textarea placeholder="Ej: Losartán 50mg diario"></textarea>
                    </div>
                </div>
            </div>

            <div class="card emergency-card">
                <h2 class="card-title">Contactos de Emergencia</h2>
                
                <div class="data-row">
                    <span class="label">Contacto Principal</span>
                    <div class="input-group">
                        <textarea placeholder="Nombre y teléfono"></textarea>
                    </div>
                </div>
                
                <div class="data-row">
                    <span class="label">Contacto Secundario</span>
                    <div class="input-group">
                        <textarea placeholder="Nombre y teléfono"></textarea>
                    </div>
                </div>
                
                <div class="data-row">
                    <span class="label">Médico Tratante</span>
                    <div class="input-group">
                        <textarea placeholder="Nombre y teléfono"></textarea>
                    </div>
                </div>
            </div>
        </div>

        <footer class="footer">
            <p>SaveBand © 2026 | Datos Medicos Personales<br>
            </p>
        </footer>
    </div>

    <script>
        // Auto-guardado en localStorage
        document.addEventListener('DOMContentLoaded', function() {
            const inputs = document.querySelectorAll('input, textarea, select');
            
            // Cargar datos guardados
            inputs.forEach(input => {
                const savedValue = localStorage.getItem(input.name || input.placeholder);
                if (savedValue) {
                    input.value = savedValue;
                }
            });
            
            // Guardar al escribir
            inputs.forEach(input => {
                input.addEventListener('input', function() {
                    localStorage.setItem(this.name || this.placeholder, this.value);
                });
            });
        });
    </script>
</body>
</html>
