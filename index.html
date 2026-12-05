<!DOCTYPE html>
<html lang="en">
<head>
	<meta charset="UTF-8">
	<meta name="viewport" content="width=device-width, initial-scale=1.0">
	<title>Place Viewer</title>
	<link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" integrity="sha256-p4NxAoJBhIIN+hmNHrzRCf9tD/miZyoHS5obTRR9BMY=" crossorigin=""/>
	<meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no, initial-scale=1.0, maximum-scale=1.0">
	<style>
		#map {
			height: 98vh;
		}
	</style>
</head>
<body>
	<script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js" integrity="sha256-20nQCchB9co0qIjJZRGuk2/Z9VM+kNiyxNV1lvTlZBo=" crossorigin=""></script>
	<div id="map"></div>
	<script>
		const map = L.map('map').setView([-33.84031075, 151.20391819590887], 13);
		const params = new URLSearchParams(window.location.search)
		
		let userMarker;

		function showPosition(position) {
			var lat = position.coords.latitude;
			var lon = position.coords.longitude;
			if (!userMarker) {
				userMarker = L.circle([lat, lon], {
					color: 'blue',
					fillColor: '#30f',
					fillOpacity: 0.5,
					radius: position.coords.accuracy
				}).addTo(map);
			} else {
				userMarker.setLatLng([lat, lon]);
			}
		}

		if (params.has('watch')) navigator.geolocation.watchPosition(showPosition, console.log);
		
		function onEachFeature(feature, layer, show_name) {
			 if (!feature.properties) feature.properties = {};

			 if (feature.properties.type == 'wikipedia') {
			    layer.bindPopup(`<a href="https://en.wikipedia.org/w/index.php?curid=${feature.properties.pageid}" target="_blank">${feature.properties.title}</a>`);
			 }
		}

		function add_feature(feature) {
			const path = "/json/" + feature + ".json";
			console.log("Fetching", path);
			return fetch(path).then(response => {
				if (!response.ok) throw new Error('Network response was not ok: ' + response.statusText);
				return response.json();
			}).then(data => {
				if (data.type == "FeatureCollection") {
					for (let i = 0; i < data["features"].length; i++) {
						if (!data["features"][i].properties) data["features"][i].properties = {};
					}
				}
				if (data.type == "FeatureList") {
					return add_features(data.features);
				} else {
					return L.geoJSON(data, {
					       	pointToLayer: (feature, latlng) => {
							console.log(feature, latlng);
							if (feature.properties?.radius) return new L.Circle(latlng, feature.properties.radius);

							return new L.Circle(latlng, 3);
						},
						style: {color: "red"},
						onEachFeature: (feature_, layer) => onEachFeature(feature_, layer, feature)
					}).addTo(map).getBounds();
				}
			}).catch(error => {
				console.log("Error while adding loading feature '" + feature + "'");
				console.error(error);
				return null;
			});
		}

		function reduce_bounds(bounds) {
			let bounds_ = bounds.filter(x => x !== null);
			return bounds_.length? bounds_.reduce((a, b) => a.extend(b)): null;
		}

		function add_features(features) {
			return Promise.all(features.map(add_feature)).then(reduce_bounds);
		}

		L.tileLayer('https://tile.openstreetmap.org/{z}/{x}/{y}.png', {
			maxZoom: 25,
			attribution: '&copy; <a href="http://www.openstreetmap.org/copyright">OpenStreetMap</a>'
		}).addTo(map);

		if (params.has('click'))
			map.on('click', e => {
				const lat = e.latlng.lat.toFixed(8);
				const lon = e.latlng.lng.toFixed(8);
				console.log(lat, lon);
				window.open(`https://openstreetmap.org/query?lat=${lat}&lon=${lon}`);
			});

		if (params.has('show')) {
		   add_features(params.get('show').split(',')).then(bounds => {
		     if (bounds) map.fitBounds(bounds);
		   });
		}
	</script>
</body>
</html>