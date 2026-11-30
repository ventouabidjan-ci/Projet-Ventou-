```html name=admin.html
<!doctype html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Administration</title>
  <style>
    :root {
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
      color: #172033;
      background: #f4f6fb;
    }

    body {
      margin: 0;
    }

    .layout {
      display: grid;
      grid-template-columns: 220px 1fr;
      min-height: 100vh;
    }

    aside {
      padding: 24px 16px;
      color: white;
      background: #18233a;
    }

    aside h1 {
      margin: 0 0 24px;
      font-size: 20px;
    }

    aside a {
      display: block;
      margin: 4px 0;
      padding: 10px 12px;
      border-radius: 8px;
      color: #dce4f6;
      text-decoration: none;
    }

    aside a:hover,
    aside a.active {
      color: white;
      background: #293a5b;
    }

    main {
      padding: 32px;
    }

    h2 {
      margin-top: 0;
    }

    .cards {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
      gap: 16px;
      margin-bottom: 24px;
    }

    .card {
      padding: 20px;
      border: 1px solid #e1e6ef;
      border-radius: 12px;
      background: white;
      box-shadow: 0 4px 16px rgb(23 32 51 / 6%);
    }

    .card strong {
      display: block;
      margin-top: 8px;
      font-size: 28px;
    }

    .panel {
      border: 1px solid #e1e6ef;
      border-radius: 12px;
      background: white;
      overflow-x: auto;
    }

    table {
      width: 100%;
      border-collapse: collapse;
    }

    th,
    td {
      padding: 14px 16px;
      border-bottom: 1px solid #edf0f5;
      text-align: left;
    }

    th {
      background: #fafbfd;
    }

    tr:last-child td {
      border-bottom: 0;
    }

    .badge {
      display: inline-block;
      padding: 4px 8px;
      border-radius: 999px;
      font-size: 12px;
      background: #dff5e5;
      color: #19713a;
    }

    @media (max-width: 700px) {
      .layout {
        grid-template-columns: 1fr;
      }

      aside {
        display: flex;
        gap: 8px;
        align-items: center;
        overflow-x: auto;
      }

      aside h1 {
        margin: 0 12px 0 0;
        white-space: nowrap;
      }

      aside a {
        white-space: nowrap;
      }

      main {
        padding: 20px;
      }
    }
  </style>
</head>
<body>
  <div class="layout">
    <aside>
      <h1>Admin</h1>
      <nav>
        <a class="active" href="#">Tableau de bord</a>
        <a href="#">Utilisateurs</a>
        <a href="#">Paramètres</a>
      </nav>
    </aside>

    <main>
      <h2>Tableau de bord</h2>

      <section class="cards" aria-label="Statistiques">
        <article class="card">
          Utilisateurs
          <strong>1 248</strong>
        </article>
        <article class="card">
          Commandes
          <strong>326</strong>
        </article>
        <article class="card">
          Revenus
          <strong>24 680 €</strong>
        </article>
      </section>

      <section class="panel" aria-label="Activité récente">
        <table>
          <thead>
            <tr>
              <th>Utilisateur</th>
              <th>Action</th>
              <th>Date</th>
              <th>Statut</th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <td>Marie Dupont</td>
              <td>Nouvelle commande</td>
              <td>30 nov. 2026</td>
              <td><span class="badge">Terminé</span></td>
            </tr>
            <tr>
              <td>Jean Martin</td>
              <td>Mise à jour du profil</td>
              <td>30 nov. 2026</td>
              <td><span class="badge">Terminé</span></td>
            </tr>
            <tr>
              <td>Sophie Bernard</td>
              <td>Nouvel abonnement</td>
              <td>29 nov. 2026</td>
              <td><span class="badge">Terminé</span></td>
            </tr>
          </tbody>
        </table>
      </section>
    </main>
  </div>
</body>
</html>
```
