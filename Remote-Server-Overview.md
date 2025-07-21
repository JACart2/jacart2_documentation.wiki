# Overview

# Server

The server is hosted on an AWS EC2 instance, and is responsible for serving the dashboard page to clients and handling communication with our carts. It uses an API along with WebSocket connections to enable real-time updates as our carts travel.

## API Endpoints

All endpoints are appended after `http://<server_ip>/api/`.

**`POST /vehicles/register/`**
- Registers a cart with the provided name, and instantiates a ROSListener for that cart
- _Request Body:_
   - `name`: The cart's name (used as an identifier in Redis)
   - `port` (optional): The ROS bridge WebSocket port
   - `url` (optional): The full ROS bridge WebSocket url (e.g. `ws://10.147.17.15:9090`)
      - _Must use ZeroTier IP_
- If `port` is provided, the IP address that the request is made from will be used (this usually won't work, since we want to use the ZeroTier IP)
- If `url` is provided, that address will be used to connect to ROS

**`GET /vehicles/`**
- Returns a JSON formatted list of all vehicles currently registered with the server

**`GET /vehicles/<name>`**
- Returns the cart with the provided name

**`PUT /vehicles/<name>`**
- Updates an existing cart with any data provided in the request body

**`DELETE /vehicles/<name>`**
- Deletes a cart with the provided name

**`POST /vehicles/<name>/toggle-help`**
- Toggles whether a cart is currently requesting help
- _Request Body:_
   - `helpRequested` (optional): If provided, this value will be used instead of the default toggle behavior

# Dashboard