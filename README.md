<style>
  body {
    margin: 0;
    font-family: 'Poppins', Arial, Helvetica, sans-serif;
    background: #F5F5F5;
    color: #333;
    line-height: 1.6;
  }

  header {
    background: linear-gradient(135deg,#0A4E92,#7AC943);
    color: #fff;
    padding: 60px 20px 40px 20px;
    text-align: center;
    border-bottom-left-radius: 50px;
    border-bottom-right-radius: 50px;
  }

  header img {
    max-width: 150px;
    width: 40%;
    margin-bottom: 20px;
    border-radius: 20px;
    border: 3px solid #fff;
  }

  header h1 {
    margin: 10px 0 0 0;
    font-size: 2.5rem;
    font-weight: 700;
  }

  header h3 {
    font-weight: 500;
    margin: 10px 0;
    font-size: 1.3rem;
  }

  header p {
    font-size: 1rem;
    max-width: 90%;
    margin: 10px auto;
  }

  .btn {
    display: inline-block;
    margin-top: 20px;
    padding: 12px 25px;
    background: #7AC943;
    color: #fff;
    text-decoration: none;
    font-weight: 600;
    border-radius: 40px;
    transition: 0.3s;
    cursor: pointer;
    font-size: 1rem;
  }

  .btn:hover {
    background: #69B93B;
    transform: translateY(-2px);
  }

  section {
    padding: 40px 20px;
    max-width: 1100px;
    margin: auto;
  }

  section h2 {
    text-align: center;
    color: #0A4E92;
    margin-bottom: 30px;
    font-size: 2rem;
  }

  .grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 20px;
  }

  .card {
    background: #fff;
    padding: 20px;
    border-radius: 20px;
    box-shadow: 0 6px 15px rgba(0,0,0,0.1);
    transition: 0.3s;
    font-size: 0.95rem;
  }

  .card:hover {
    transform: translateY(-3px);
    box-shadow: 0 10px 20px rgba(0,0,0,0.15);
  }

  #formulario {
    display: none;
    max-width: 95%;
    margin: 20px auto;
    background: #fff;
    padding: 20px;
    border-radius: 20px;
    box-shadow: 0 8px 20px rgba(0,0,0,0.1);
  }

  #formulario input, #formulario textarea {
    width: 100%;
    padding: 10px;
    margin: 8px 0;
    border-radius: 10px;
    border: 1px solid #ccc;
    font-size: 1rem;
  }

  #formulario button {
    width: 100%;
    padding: 12px;
    background: #0A4E92;
    color: #fff;
    border: none;
    border-radius: 40px;
    cursor: pointer;
    font-weight: 600;
    transition: 0.3s;
    font-size: 1rem;
  }

  #formulario button:hover {
    background: #0ad658;
  }

  footer {
    background: #0A4E92;
    color: #fcf9f9;
    text-align: center;
    padding: 20px;
    border-top-left-radius: 50px;
    border-top-right-radius: 50px;
    font-size: 0.9rem;
  }

  /* Responsividade */
  @media(max-width: 768px){
    header h1 { font-size: 2rem; }
    header h3 { font-size: 1.1rem; }
    header img { max-width: 120px; }
    section h2 { font-size: 1.7rem; }
    .btn { font-size: 0.95rem; padding: 10px 20px; }
    .card { font-size: 0.9rem; padding: 15px; }
  }

  @media(max-width: 480px){
    header h1 { font-size: 1.7rem; }
    header h3 { font-size: 1rem; }
    .btn { font-size: 0.9rem; padding: 8px 18px; }
    section h2 { font-size: 1.5rem; }
    .card { font-size: 0.85rem; padding: 12px; }
  }
</style>
