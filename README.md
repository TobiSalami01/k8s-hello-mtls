# k8s-hello-mtls
Secure Flask Application on Kubernetes Using Mutual TLS (mTLS), Ingress-NGINX & cert-manager

This project is a complete, end-to-end Kubernetes security lab demonstrating how to protect an application using **Mutual TLS (mTLS)** with:

- Minikube  
- Ingress-NGINX  
- cert-manager  
- A custom Certificate Authority (CA)  
- Client certificate authentication  

It deploys a simple Flask API that only responds when the client presents a **valid certificate issued by your CA**.  
This is a real-world pattern used in fintech, government cloud, internal microservices, and zero-trust architectures.

---

What This Project Shows

 ✔️ Full TLS + Mutual TLS authentication  
Both the server and client must show valid certificates.

✔️ Custom Root CA + automated certificate issuance  
cert-manager generates the CA, server cert, and client cert.

✔️ Ingress-NGINX enforcing client authentication  
Traffic is allowed **only** when the client presents a certificate signed by your CA.

✔️ Clean, modular structure  
Separated into `app/`, `infra/terraform/`, and `kubernetes/overlays/`.

---

## 📁 Project Structure

