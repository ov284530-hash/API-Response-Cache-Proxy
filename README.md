from flask import Flask, request, jsonify
import requests
import time

app = Flask(__name__)

CACHE = {}
TTL = 300  # 5 minutes cache TTL

# Configure API endpoints to proxy
API_ENDPOINTS = {
    '/maps': 'https://maps.googleapis.com',
    '/weather': 'https://api.weatherapi.com'  # Example weather API
}

@app.route('/<path:path>', methods=['GET'])
def proxy(path):
    full_path = '/' + path
    for prefix, base_url in API_ENDPOINTS.items():
        if full_path.startswith(prefix):
            # Build target URL
            target_path = full_path[len(prefix):]
            target_url = base_url + target_path
            if request.query_string:
                target_url += '?' + request.query_string.decode('utf-8')
            
            cache_key = target_url
            
            # Check cache
            if cache_key in CACHE:
                response_data, timestamp = CACHE[cache_key]
                if time.time() - timestamp < TTL:
                    return jsonify(response_data)
            
            # Fetch from API
            try:
                resp = requests.get(target_url, timeout=10)
                resp.raise_for_status()
                data = resp.json()
                CACHE[cache_key] = (data, time.time())
                return jsonify(data)
            except requests.RequestException as e:
                return jsonify({'error': f'Failed to fetch from API: {str(e)}'}), 500
    
    return jsonify({'error': 'Unknown endpoint'}), 404

@app.route('/')
def index():
    return '''
    <h1>API Response Cache Proxy</h1>
    <p>Proxy endpoints:</p>
    <ul>
        <li>/maps/* -> Google Maps API</li>
        <li>/weather/* -> Weather API</li>
    </ul>
    <p>Example: /weather/v1/current.json?key=YOUR_KEY&q=London</p>
    '''

if __name__ == "__main__":
    app.run(host='0.0.0.0', port=8080, debug=True)
