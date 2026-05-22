 BookyHome — Plataforma de Venta de Libros
Proyecto: BookyHome
Tipo: Aplicación web/móvil para comercialización de libros (físicos y digitales)
Arquitectura: Cliente-Servidor · Multiplataforma · Multi-dispositivo
🎯 Descripción del Proyecto
BookyHome es una plataforma digital que conecta usuarios compradores con negocios vendedores de libros. Permite la publicación, búsqueda, compra y gestión de libros, integrando funcionalidades de comunicación, pagos digitales, valoraciones, promociones y moderación de contenido.
👥 Actores del Sistema
Table
Actor	Rol
Usuario	Cliente que busca, compra, valora y gestiona libros
Negocio	Tienda o vendedor que publica y gestiona su catálogo
Administrador	Gestiona usuarios, moderación y control del sistema
Sistema	Procesos automáticos (notificaciones, sincronización, recomendaciones)
📋 Historias de Usuario (35 HU)
Table
ID	Historia	Actor	Prioridad	Puntos
HU01	Registrar usuario con validación y confirmación	Usuario	Alta	40
HU02	Publicar libros en la plataforma	Negocio	Alta	50
HU03	Buscar libros por título o autor	Usuario	Alta	35
HU04	Filtrar libros por categoría	Usuario	Media	25
HU05	Comunicarse con el vendedor	Usuario	Alta	50
HU06	Calificar y comentar libros	Usuario	Media	45
HU07	Guardar libros en favoritos	Usuario	Media	35
HU08	Reportar publicaciones inapropiadas	Usuario	Alta	40
HU09	Recibir recomendaciones personalizadas	Usuario	Media	55
HU10	Gestionar publicaciones de libros	Negocio	Alta	45
HU11	Visualizar catálogo de libros	Usuario	Alta	40
HU12	Visualizar ficha detallada de libro	Usuario	Alta	35
HU13	Recibir notificaciones de mensajes	Negocio	Alta	45
HU14	Gestionar perfil de usuario	Usuario	Media	35
HU15	Gestionar perfil de negocio	Negocio	Media	35
HU16	Validar disponibilidad de libros	Sistema	Alta	40
HU17	Calificar libros	Usuario	Media	45
HU18	Guardar historial de interacción	Usuario	Media	35
HU19	Gestionar stock de libros	Negocio	Alta	40
HU20	Crear promociones y descuentos	Negocio	Media	35
HU21	Realizar pagos digitales	Usuario	Alta	60
HU22	Confirmar transacciones	Sistema	Alta	50
HU23	Reportar publicaciones	Usuario	Media	40
HU24	Moderar contenido publicado	Sistema	Alta	70
HU25	Gestionar usuarios desde el panel	Administrador	Alta	65
HU26	Recibir recomendaciones personalizadas	Sistema	Alta	60
HU27	Compartir publicaciones en redes sociales	Usuario	Media	55
HU28	Consultar estadísticas de ventas	Negocio	Alta	50
HU29	Acceder desde múltiples dispositivos	Usuario	Media	45
HU30	Sincronización de datos en múltiples dispositivos	Sistema	Media	50
HU31	Publicar reseñas verificadas	Usuario	Alta	45
HU32	Registrar opciones de envío	Negocio	Alta	50
HU33	Comparar libros lado a lado	Usuario	Media	50
HU34	Usar carrito de compras	Sistema	Media	50
HU35	Recibir notificaciones de novedades	Usuario	Media	50
Total estimado de puntos: ~1,575
⚙️ Requerimientos Funcionales (30 RF)
Table
ID	Actor	Requisito	Descripción
RF01	Usuario	Registro de usuario	Registro con correo, contraseña y nombre
RF02	Usuario	Inicio de sesión	Login con correo y contraseña
RF03	Usuario	Recuperación de contraseña	Verificación por correo electrónico
RF04	Usuario	Cierre de sesión	Cierre manual desde cualquier dispositivo
RF05	Negocio	Publicación de libros	Título, autor, categoría, descripción y precio
RF06	Negocio	Gestión de publicaciones	Editar o eliminar libros publicados
RF07	Usuario	Búsqueda de libros	Por título, autor o palabra clave
RF08	Usuario	Filtrado por categoría	Novela, ciencia, tecnología, etc.
RF09	Usuario	Visualización de catálogo	Catálogo con libros disponibles
RF10	Usuario	Visualización detallada	Ficha completa del libro
RF11	Usuario	Comunicación con vendedor	Mensajería para acordar compra/entrega
RF12	Negocio	Notificaciones de mensajes	Alertas en tiempo real de nuevos mensajes
RF13	Usuario	Gestión de perfil	Editar nombre, teléfono y dirección
RF14	Negocio	Gestión de perfil	Editar nombre, contacto y descripción de tienda
RF15	Sistema	Validación de disponibilidad	Indicar formato físico o digital
RF16	Sistema	Registro de actividad	Logs de publicaciones, mensajes y transacciones
RF17	Usuario	Valoración de libros	Calificación con estrellas y comentarios
RF18	Usuario	Lista de favoritos	Guardar libros para revisar después
RF19	Usuario	Historial de interacción	Libros vistos y mensajes enviados
RF20	Negocio	Gestión de stock	Cantidad disponible y actualización automática
RF21	Negocio	Promociones y descuentos	Crear ofertas visibles en el catálogo
RF22	Usuario	Métodos de pago	Tarjeta, transferencia, billeteras electrónicas
RF23	Sistema	Confirmación de transacciones	Correo o notificación post-pago
RF24	Usuario	Reporte de publicaciones	Denunciar información falsa o inapropiada
RF25	Administrador	Moderación de contenido	Revisar y eliminar publicaciones
RF26	Administrador	Gestión de usuarios	Bloquear, activar o eliminar cuentas
RF27	Sistema	Recomendaciones personalizadas	Basadas en búsquedas y favoritos
RF28	Usuario	Compartir publicaciones	Redes sociales o enlace directo
RF29	Negocio	Estadísticas de ventas	Reportes de interacción y ventas
RF30	Sistema	Multidispositivo	Acceso sincronizado desde móvil, tablet o PC
🔒 Requerimientos No Funcionales (12 RNF)
Table
ID	Atributo de Calidad	Requisito
RNF01	Seguridad de Datos	Cifrado HTTPS/TLS y hashing seguro de contraseñas
RNF02	Seguridad de Accesos	Autenticación robusta y verificación por correo
RNF03	Rendimiento	Búsquedas y carga de catálogo en < 3 segundos
RNF04	Escalabilidad	Soporte para crecimiento de usuarios y publicaciones
RNF05	Alta Disponibilidad	99% de uptime mensual
RNF06	Mantenibilidad	Arquitectura modular y código documentado
RNF07	Compatibilidad	Responsive: móvil, tablet, PC y navegadores principales
RNF08	Usabilidad	Interfaz intuitiva bajo principios UX
RNF09	Conformidad Legal	Cumplimiento de protección de datos y privacidad
RNF10	Tiempo de Respuesta	Login, búsqueda y publicación en < 3 segundos
RNF11	Recuperación	Backup y restauración ante fallos críticos
RNF12	Eficiencia de Recursos	Optimización de CPU, memoria y ancho de banda

🗂️ Estructura de Datos Principal
Entidades Core
Table
Entidad	Atributos Clave
Usuario	id, nombre, email, contraseña (hash), teléfono, dirección, rol, email_verificado, created_at
Negocio	id, usuario_id, nombre_tienda, descripción, contacto, dirección, logo, rating_promedio
Libro	id, negocio_id, título, autor, categoría, descripción, precio, formato (físico/digital), stock, imagen_url, estado
Favorito	id, usuario_id, libro_id, created_at
Mensaje	id, emisor_id, receptor_id, libro_id, contenido, created_at, leído
Calificación	id, usuario_id, libro_id, estrellas, comentario, compra_verificada, created_at
Transacción	id, usuario_id, negocio_id, libro_id, monto, método_pago, estado, fecha
Reporte	id, usuario_id, libro_id, motivo, descripción, estado, admin_id, created_at
Promoción	id, negocio_id, libro_id, porcentaje_descuento, fecha_inicio, fecha_fin, activa
Notificación	id, usuario_id, tipo, mensaje, leída, created_at
🚀 Funcionalidades Destacadas
Table
Módulo	Características
🔐 Autenticación	Registro con validación de email, login, recuperación de contraseña, verificación de correo
📖 Catálogo	Búsqueda inteligente, filtros por categoría, vista detallada, comparación de hasta 3 libros
💬 Mensajería	Chat privado usuario-negocio, notificaciones en tiempo real, historial de conversaciones
⭐ Valoraciones	Calificación 1-5 estrellas, comentarios, etiqueta "compra verificada", moderación automática
🛒 Carrito & Pagos	Carrito persistente, múltiples métodos de pago, confirmación de transacciones
📊 Panel de Negocio	Gestión de stock, estadísticas de ventas con gráficos, promociones, opciones de envío
🔧 Administración	Moderación de contenido, gestión de usuarios, registro de actividades
🤖 Recomendaciones	Algoritmo basado en historial de búsqueda y favoritos
📱 Multi-dispositivo	Sincronización automática de datos en segundo plano