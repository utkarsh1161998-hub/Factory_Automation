pip install pymodbus

import time
import logging
from pymodbus.client import ModbusTcpClient

# Configure basic logging for industrial tracing
logging.basicConfig(level=logging.INFO, format="%(asctime)s - %(levelname)s - %(message)s")
logger = logging.getLogger("FactoryMonitor")

# --- INDUSTRIAL HARDWARE CONFIGURATION ---
PLC_IP = "192.168.1.50"       # Replace with your PLC/Gateway IP address
PLC_PORT = 502                # Standard Modbus TCP port

# Register Maps (Consult your PLC / Sensor manual)
TEMP_SENSOR_REG = 100         # Holding register where temperature is stored
COOLING_VALVE_COIL = 10       # Coil address controlling the physical cooling valve

# Automation Thresholds
TEMP_LIMIT = 75.0             # Max safe temperature in °C
POLL_INTERVAL = 1.0           # Loop cycle time in seconds


def run_factory_automation():
    # Initialize the Modbus TCP client
    client = ModbusTcpClient(PLC_IP, port=PLC_PORT)
    
    logger.info(f"Attempting connection to PLC at {PLC_IP}:{PLC_PORT}...")
    if not client.connect():
        logger.error("Failed to connect to the PLC. Check network path and IP settings.")
        return

    logger.info("Successfully connected to PLC. Starting control loop...")
    
    try:
        while True:
            # 1. READ: Pull 16-bit analog temperature value (Holding Register)
            # Modbus registers are integers, so raw value is often scaled (e.g., 23.5°C is sent as 235)
            response = client.read_holding_registers(address=TEMP_SENSOR_REG, count=1, slave=1)
            
            if response.isError():
                logger.warning(f"Failed to read register {TEMP_SENSOR_REG}: {response}")
                time.sleep(POLL_INTERVAL)
                continue
                
            raw_temp = response.registers[0]
            temperature = raw_temp / 10.0  # Apply scale factor (divide by 10)
            
            logger.info(f"Current Temperature: {temperature} °C")
            
            # 2. ANALYZE & WRITE: Compare against threshold and act
            if temperature > TEMP_LIMIT:
                logger.warning(f"⚠️ HIGH TEMP DETECTED ({temperature}°C)! Activating cooling valve...")
                # Write True (1) to coil 10 to turn on the physical valve
                client.write_coil(address=COOLING_VALVE_COIL, value=True, slave=1)
            else:
                # Temperature is safe, ensure cooling valve is shut (False/0)
                # This acts as a simple thermostat hysteresis
                client.write_coil(address=COOLING_VALVE_COIL, value=False, slave=1)
                
            time.sleep(POLL_INTERVAL)

    except KeyboardInterrupt:
        logger.info("Automation script stopped by operator.")
    except Exception as e:
        logger.error(f"Unexpected system error: {e}")
    finally:
        # 3. SAFE SHUTDOWN: Always clean up connections and force unsafe outputs to OFF
        logger.info("Entering safe state: Turning off cooling valve actuator and closing connection.")
        try:
            client.write_coil(address=COOLING_VALVE_COIL, value=False, slave=1)
        except Exception:
            logger.error("Could not force valve closed during shutdown!")
        client.close()

if __name__ == "__main__":
    run_factory_automation()
