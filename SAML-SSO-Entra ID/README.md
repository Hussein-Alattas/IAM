# SAML 2.0 Single Sign-On (SSO) with Microsoft Entra ID

## Table of Contents

1. [Introduction](#introduction)
2. [Technologies Used](#technologies-used)
3. [How the Project Works](#how-the-project-works)
4. [SAML Fundamentals](#saml-fundamentals)
5. [SAML Architecture](#saml-architecture)
6. [SAML Components](#saml-components)
7. [Anatomy of a SAML Response](#anatomy-of-a-saml-response)
8. [SAML Authentication Flow](#saml-authentication-flow)
9. [SAML Configuration in Microsoft Entra ID](#saml-configuration-in-microsoft-entra-id)
10. [Certificates and Security](#certificates-and-security)
11. [Claims and Attributes](#claims-and-attributes)
12. [The Fun Part: SAML Troubleshooting](#the-fun-part-saml-troubleshooting)
13. [SAML Analysis Demo (Video)](#saml-analysis-demo-video)
14. [References and Useful Resources](#references-and-useful-resources)

---

## Introduction

This project is a hands-on implementation and deep dive into **SAML 2.0 Single Sign-On (SSO) using Microsoft Entra ID**.

The goal was to understand how SAML authentication works in an enterprise environment, from establishing trust between an Identity Provider (IdP) and a Service Provider (SP) to configuring SSO and analyzing authentication messages.

Throughout this project, I explored the SAML architecture, authentication flow, XML-based assertions, signing certificates, claims, and user attributes. I also configured a SAML Enterprise Application in Microsoft Entra ID and tested both SP-initiated and IdP-initiated authentication.

A major part of this project focuses on practical troubleshooting: capturing and decoding SAML messages, inspecting responses, identifying common authentication failures, and understanding how to resolve them.

This project combines hands-on configuration with practical IAM concepts that are commonly used to manage authentication and access to enterprise applications.

## Technologies Used

- **Microsoft Entra ID** – SAML IdP
- **SAML 2.0** – SSO protocol
- **Enterprise Applications** – SSO setup
- **SAML Toolkit** – Test SP
- **SAML-tracer** – Capture messages
- **SAML Decoder** – Decode messages
- **XML** – Message format
- **OpenSSL** – Certificate inspection
- **Sign-in Logs** – Troubleshooting
- **Graph PowerShell** – App settings

## How the Project Works

### What You Will Learn

By the end of this project, you will be able to:

- Explain SAML SSO and draw its architecture.
- Configure and test a SAML application in Microsoft Entra ID.
- Analyze SAML requests and responses, including NameID, claims and certificates.
- Rotate signing certificates safely.
- Troubleshoot common SAML authentication errors.

### What You Need for the project

- **Microsoft Entra ID:** A test tenant (non-production).
- **Permissions:** Cloud Application Administrator, Application Administrator, or app owner.
- **Test User:** An account assigned to the application.
- **Browser Extension:** SAML-tracer to capture SAML messages.
- **Optional Tools:** Python 3 and OpenSSL for decoding and certificate exercises.

### Project Modules

| # | Module | What You Will Learn | Practice |
|---|---|---|---|
| 1 | Fundamentals | Understand SAML and SSO | IdP / SP quiz |
| 2 | Architecture | Understand SAML components and trust | Draw the architecture |
| 3 | Components | Identify SAML fields and their purpose | XML analysis |
| 4 | Authentication Flow | Understand SP- and IdP-initiated flows | Capture a login |
| 5 | Entra ID Configuration | Configure and test a SAML application | SAML Toolkit lab |
| 6 | Certificates & Security | Safely rotate signing certificates | Certificate lab |
| 7 | Claims & Attributes | Configure NameID, claims and groups | Claims lab |
| 8 | Troubleshooting | Diagnose common SAML errors | Break and fix lab |

## SAML Fundamentals

### What Is SAML and What Problem Does It Solve?

#### The Problem

Imagine a company with 20 applications. Without SSO, employees may need 20 different usernames and passwords.

This makes logging in difficult, increases password-related issues, and makes access management harder for IT teams.

#### The Solution: SAML and Single Sign-On (SSO)

**SAML 2.0 (Security Assertion Markup Language)** is an XML-based authentication protocol commonly used to enable **Single Sign-On (SSO)**.

It allows users to sign in once through a trusted Identity Provider (IdP) and access multiple applications without entering their credentials every time.

The IdP authenticates the user and sends the application a digitally signed message called a **SAML Assertion**.

The assertion confirms the user's identity and may include information such as their name and email address.

**The key idea:** SAML is the protocol that makes this trusted communication between the Identity Provider and Service Provider possible. It shares identity information, not passwords.

## The Three Players

| Player                      | Example                | Role                                                    |
| --------------------------- | ---------------------- | ------------------------------------------------------- |
| **User**                    | Employee               | Wants to access an application                          |
| **Identity Provider (IdP)** | Microsoft Entra ID     | Authenticates the user and issues a signed assertion    |
| **Service Provider (SP)**   | Salesforce, ServiceNow | Trusts the IdP and grants access based on the assertion |

<img width="900" height="1024" alt="SAML SSO - The Big Picture" src="https://github.com/user-attachments/assets/804d1e21-8295-4241-8e7d-e0da6f896a7c" />

## SAML Architecture




## SAML Components

## Anatomy of a SAML Response

## SAML Authentication Flow

## SAML Configuration in Microsoft Entra ID

## Certificates and Security

## Claims and Attributes

## The Fun Part: SAML Troubleshooting

## SAML Analysis Demo (Video)

## References and Useful Resources
