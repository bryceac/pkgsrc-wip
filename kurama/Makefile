# $NetBSD$

DISTNAME=	kurama-0.7.4
CATEGORIES=	www
MASTER_SITES=	${MASTER_SITE_GITHUB:=bryceac/}
GITHUB_TAG=	refs/tags/v${PKGVERSION_NOREV}

MAINTAINER=	tonyhawk2100@gmail.com
HOMEPAGE=	https://kurama.cc/
COMMENT=	Static site generator for simple websites
LICENSE=	mit

WRKSRC=	${WRKDIR}/${DISTNAME}

USE_LANGUAGES=		c
INSTALLATION_DIRS=	bin

.include "cargo-depends.mk"

do-install:
	${INSTALL_PROGRAM} ${WRKSRC}/target/release/kurama \
		${DESTDIR}${PREFIX}/bin/kurama

.include "../../lang/rust/cargo.mk"
.include "../../mk/bsd.pkg.mk"
