# registration-form-in-react
App.jsx

import React, { useState } from "react";
import "./App.css";

function App() {
  const [form, setForm] = useState({
    name: "",
    email: "",
    phone: "",
    gender: "",
    department: "",
    password: ""
  });

  const [message, setMessage] = useState("");
  const [submitted, setSubmitted] = useState(false);

  const handleChange = (e) => {
    setForm({
      ...form,
      [e.target.name]: e.target.value
    });
    setMessage("");
  };

  const handleSubmit = (e) => {
    e.preventDefault();

    if (!/^[0-9]{10}$/.test(form.phone)) {
      setMessage("Please enter a valid 10-digit phone number");
      setSubmitted(false);
      return;
    }

    if (form.password.length < 6) {
      setMessage("Password must contain at least 6 characters");
      setSubmitted(false);
      return;
    }

    setSubmitted(true);
    setMessage("Registration Successful!");

    console.log("Student Details:", {
      ...form,
      password: "[hidden]"
    });
  };

  return (
    <div className="container">
      <div className="form-box">

        <h1>Student Registration Form</h1>
        <p>Enter your details below</p>

        <form onSubmit={handleSubmit}>

          <label>Full Name</label>
          <input
            type="text"
            name="name"
            placeholder="Enter your name"
            value={form.name}
            onChange={handleChange}
            required
          />

          <label>Email Address</label>
          <input
            type="email"
            name="email"
            placeholder="Enter your email"
            value={form.email}
            onChange={handleChange}
            required
          />

          <label>Phone Number</label>
          <input
            type="tel"
            name="phone"
            placeholder="Enter 10 digit number"
            value={form.phone}
            onChange={handleChange}
            required
          />

          <label>Gender</label>
          <select
            name="gender"
            value={form.gender}
            onChange={handleChange}
            required
          >
            <option value="">Select Gender</option>
            <option value="Male">Male</option>
            <option value="Female">Female</option>
            <option value="Other">Other</option>
          </select>

          <label>Department</label>
          <select
            name="department"
            value={form.department}
            onChange={handleChange}
            required
          >
            <option value="">Select Department</option>
            <option value="Computer Science">Computer Science</option>
            <option value="Information Technology">Information Technology</option>
            <option value="Electronics">Electronics</option>
            <option value="Mechanical">Mechanical</option>
            <option value="Civil">Civil</option>
          </select>

          <label>Password</label>
          <input
            type="password"
            name="password"
            placeholder="Create password"
            value={form.password}
            onChange={handleChange}
            minLength="6"
            required
          />

          <button type="submit">
            Register
          </button>

        </form>

        {message && (
          <h3 className={submitted ? "success" : "error"}>
            {message}
          </h3>
        )}

        {submitted && (
          <div className="details">
            <h3>Registered Student Details</h3>
            <p><b>Name:</b> {form.name}</p>
            <p><b>Email:</b> {form.email}</p>
            <p><b>Phone:</b> {form.phone}</p>
            <p><b>Gender:</b> {form.gender}</p>
            <p><b>Department:</b> {form.department}</p>
          </div>
        )}

      </div>
    </div>
  );
}

export default App;

