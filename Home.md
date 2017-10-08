Flask-SQLAlchemy创建模型时怎么给字段添加注释？
SQLAlchemy1.2新增了comment参数telephone = db.Column(db.String(11), nullable=False, comment='电话')，然而1.2版还没正式发布