# Casio M12 / 82H108 Melody Alarm Watch for MiSTer FPGA

Recreación en Verilog/SystemVerilog del clásico reloj musical **Casio Módulo 82 (H108)** para **MiSTer FPGA**. Incluye el motor lógico completo del reloj, el sintetizador piezoeléctrico con las 12 melodías oficiales y una recreación visual fiel del LCD con pentagrama animado e iluminador electroluminiscente.

---

## ✨ Características principales

* **Reloj y Calendario Perpetuo:** Sincronización automática con el RTC de MiSTer FPGA y modo de ajuste manual paso a paso (*Segundos → Hora → Minutos → Mes → Día → Día de la semana*) con parpadeo individual por campo.
* **Alarma Diaria (7 melodías):** Una melodía oficial distinta asignada a cada día de la semana.
* **Señal Horaria (Time Signal):** Doble pitido horario (`Bi-Bi`) cada hora en punto y campanadas completas del **Big Ben** automáticamente a las **12:00 PM**.
* **Citas y Eventos Especiales:**
  * **Date Alarm (2 memorias):** *Wedding March* y *Trinklied*.
  * **Birth Day:** *Happy Birthday* en la fecha configurada.
  * **Xmas:** *Jingle Bells* automático el 25 de diciembre.
* **Cronómetro y Cuenta Regresiva (Timer):** Formato `MM:SS CC` (`00:00 00`) con animación de corcheas en el pentagrama (sentido directo en cronómetro e inverso agrupado en Timer) y aviso musical al llegar a cero.
* **Audio Auténtico Módulo 82:** Las 12 melodías completas con articulación piezoeléctrica y escala ascendente de doble tono al navegar entre modos.

---

## 🎵 Lista oficial de melodías (Módulo 82)

| Día / Evento | Melodía |
| :--- | :--- |
| **Domingo** | *Moments Musicaux* (F. Schubert) |
| **Lunes** | *American Patrol* (F.W. Meacham) |
| **Martes** | *Santa Lucia* (Canción napolitana) |
| **Miércoles** | *Romanza de Amor* (Anónimo) |
| **Jueves** | *Marche Royale* |
| **Viernes** | *Kalinka* (Canción rusa) |
| **Sábado** | *Sakura Sakura* (Canción japonesa) |
| **Cita 1** | *Wedding March* (R. Wagner) |
| **Cita 2** | *Trinklied* (G. Verdi, *La Traviata*) |
| **Cumpleaños** | *Happy Birthday to You* |
| **Navidad (25/12)** | *Jingle Bells* |
| **12:00 PM / Signal** | *Big Ben* (Westminster Chime) |

---

## 🎮 Controles (Mapeo MiSTer / Gamepad)

| Botón | Función en el reloj | Acción |
| :--- | :--- | :--- |
| **A** | **MODE** (Inf. Izq.) | Cambia entre los 7 modos principales / Avanza de campo en modo ajuste. |
| **B** | **MELODY / DATE** (Inf. Der.) | Muestra fecha y prueba melodías / Incrementa valores en ajuste / Start-Stop en Cronómetro-Timer. |
| **X** | **ADJUST** (Sup. Izq.) | Mantener **2s** para entrar en modo ajuste / Toque corto para confirmar, activar/desactivar alarma o alternar Cronómetro ↔ Timer. |
| **Y** | **LIGHT** (Sup. Der.) | Enciende la retroiluminación EL del LCD / Reset en Cronómetro-Timer / Ajusta el día en Citas y Cumpleaños. |

---

## 📂 Estructura del proyecto

* `emu.sv` — Módulo principal (Top-Level) e interfaz HPS/vídeo/audio de MiSTer.
* `casio_m12_core.v` — Máquina de estados del reloj, alarmas, calendario, cronómetro y Timer.
* `casio_m12_audio.v` — Generador de ondas cuadradas y ROM de frecuencias/duraciones del Módulo 82.
* `casio_m12_video.v` — Renderizado VGA (640×480), carcasa, segmentos 7-seg, fuentes 5×7 y pentagrama animado.

---

## 🛠️ Compilación

1. Abre el proyecto `.qpf` en **Intel Quartus Prime** (versión compatible con MiSTer FPGA).
2. Ejecuta **Compile Design** para generar el archivo `.rbf` en la carpeta `output_files/`.
3. Copia el `.rbf` resultante a la carpeta `/media/fat/_Other/` (o raíz de la SD) de tu MiSTer FPGA.
