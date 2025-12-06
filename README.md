# Capify
// Mock data for demo (in real app, use a database)
let requests = JSON.parse(localStorage.getItem('requests')) || [];
let currentUser = null;

// Login logic
document.getElementById('login-form').addEventListener('submit', function(e) {
    e.preventDefault();
    const username = document.getElementById('username').value;
    const password = document.getElementById('password').value;
    const message = document.getElementById('login-message');

    // Mock authentication: admin is 'admin'/'admin', clients can be any username/password
    if (username === 'admin' && password === 'admin') {
        currentUser = 'admin';
        showAdminDashboard();
    } else if (username && password) {
        currentUser = username;
        showClientDashboard();
    } else {
        message.textContent = 'Invalid credentials.';
    }
});

// Show client dashboard
function showClientDashboard() {
    document.getElementById('login-container').style.display = 'none';
    document.getElementById('client-dashboard').style.display = 'block';
    document.getElementById('admin-dashboard').style.display = 'none';
}

// Show admin dashboard
function showAdminDashboard() {
    document.getElementById('login-container').style.display = 'none';
    document.getElementById('client-dashboard').style.display = 'none';
    document.getElementById('admin-dashboard').style.display = 'block';
    displayRequests();
}

// Submit service request
document.getElementById('service-form').addEventListener('submit', function(e) {
    e.preventDefault();
    const serviceType = document.getElementById('service-type').value;
    const description = document.getElementById('description').value;
    const message = document.getElementById('submit-message');

    if (serviceType && description) {
        requests.push({ user: currentUser, service: serviceType, desc: description, status: 'pending' });
        localStorage.setItem('requests', JSON.stringify(requests));
        message.textContent = 'Request submitted!';
        document.getElementById('service-form').reset();
    } else {
        message.textContent = 'Please fill all fields.';
    }
});

// Display requests for admin
function displayRequests() {
    const list = document.getElementById('requests-list');
    list.innerHTML = '';
    requests.forEach((req, index) => {
        const li = document.createElement('li');
        li.innerHTML = `
            <strong>${req.user}</strong> - ${req.service}: ${req.desc} 
            <button onclick="fulfillRequest(${index})">Fulfill</button>
        `;
        list.appendChild(li);
    });
}

// Fulfill request (mark as done)
function fulfillRequest(index) {
    requests[index].status = 'fulfilled';
    localStorage.setItem('requests', JSON.stringify(requests));
    displayRequests();
}

// Logout
document.getElementById('logout-btn').addEventListener('click', logout);
document.getElementById('admin-logout-btn').addEventListener('click', logout);

function logout() {
    currentUser = null;
    document.getElementById('login-container').style.display = 'block';
    document.getElementById('client-dashboard').style.display = 'none';
    document.getElementById('admin-dashboard').style.display = 'none';
    document.getElementById('login-form').reset();
    document.getElementById('login-message').textContent = '';
}
