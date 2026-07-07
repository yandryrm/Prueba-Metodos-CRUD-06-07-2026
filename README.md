# Prueba-Metodos-CRUD-06-07-2026

    from flask import Flask, jsonify, request
    import psycopg2-binary
    app = Flask(_name_)
    conexion = psycopg2.connect(
    host="localhost",
    database="inventario",   
    user="postgres",        
    password="12345",     
    port="5432"
    )
    print("Conexión exitosa a la base de datos 'inventario'")


@app.route('/productos', methods=['GET'])
    
    def obtener_productos():
    cursor = conexion.cursor()

    cursor.execute(
        "SELECT id, nombre, precio, activo FROM productos"
    )

    datos = cursor.fetchall()
    productos = []


    for producto in datos:
        productos.append({
            "id": producto[0],
            "nombre": producto[1],
            "precio": float(producto[2]),
            "activo": producto[3]
        })

    cursor.close()
    return jsonify(productos)




@app.route('/productos/<int:id>', methods=['GET'])
    
    def obtener_producto(id):
    cursor = conexion.cursor()

    cursor.execute(
        "SELECT id, nombre, precio, activo FROM productos WHERE id=%s",
        (id,)
    )

    producto = cursor.fetchone()
    cursor.close()

    if producto:
        return jsonify({
            "id": producto[0],
            "nombre": producto[1],
            "precio": float(producto[2]),
            "activo": producto[3]
        })

    return jsonify({
        "error": "Producto no encontrado"
    }), 404


@app.route('/productos', methods=['POST'])
    
    def crear_producto():
    datos = request.get_json()
    cursor = conexion.cursor()

    cursor.execute(
        'INSERT INTO productos(nombre, precio, activo) VALUES(%s, %s, %s) RETURNING id',
        (
            datos['nombre'], 
            datos['precio'], 
            datos.get('activo', True)
        )
    )

    nuevo_id = cursor.fetchone()[0]
    conexion.commit()
    cursor.close()

    return jsonify({
        'id': nuevo_id,
        'nombre': datos['nombre'],
        'precio': datos['precio'],
        'activo': datos.get('activo', True)
    }), 201



@app.route('/productos/<int:id>', methods=['PUT'])
    
    def actualizar_producto(id):
    datos = request.get_json()
    cursor = conexion.cursor()

    cursor.execute(
        'UPDATE productos SET nombre=%s, precio=%s, activo=%s WHERE id=%s',
        (datos['nombre'], datos['precio'], datos['activo'], id)
    )

    conexion.commit()
    cursor.close()

    return jsonify({
        'mensaje': 'Producto actualizado correctamente'
    })


@app.route('/productos/<int:id>', methods=['DELETE'])
    
    def eliminar_producto(id):
    cursor = conexion.cursor()

    cursor.execute(
        'DELETE FROM productos WHERE id=%s',
        (id,)
    )

    conexion.commit()
    cursor.close()

    return jsonify({
        'mensaje': 'Producto eliminado correctamente'
    })

    if _name_ == '_main_':
    app.run(debug=True)****
