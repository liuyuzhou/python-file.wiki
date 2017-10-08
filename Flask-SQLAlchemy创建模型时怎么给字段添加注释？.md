
SQLAlchemy1.2新增了comment参数，如需对telephone字段添加注释，如：
telephone = db.Column(db.String(11), nullable=False, comment='电话')