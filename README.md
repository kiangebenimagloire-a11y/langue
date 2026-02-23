# langue
ce projet consiste à créer un traducteur de langue 
 table SQL est initialisée :

# Création table
cursor.execute("""
CREATE TABLE IF NOT EXISTS dictionnaire (
    francais TEXT PRIMARY KEY,
    anglais TEXT
)
""")

conn.commit()
