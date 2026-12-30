# $NetBSD$

DISTNAME=	wlist-0.3.3
CATEGORIES=	misc
MASTER_SITES=	${MASTER_SITE_GITHUB:=bryceac/}
GITHUB_TAG=	refs/tags/v${PKGVERSION_NOREV}

MAINTAINER=	tonyhawk2100@gmail.com
HOMEPAGE=	https://github.com/bryceac/wlist/
COMMENT=	TODO: Short description of the package
LICENSE=	mit

WRKSRC=	${WRKDIR}/${DISTNAME}

USE_LANGUAGES=	c

.include "cargo-depends.mk"
BUILDLINK_DEPMETHOD.clang= build
.include "../../lang/clang/buildlink3.mk"

INSTALLATION_DIRS+=	bin ${PKGMANDIR}/man1
MAKE_ENV+=		LIBCLANG_PATH=${BUILDLINK_PREFIX.clang}/lib

do-install:
	${INSTALL_PROGRAM} ${WRKSRC}/target/release/wlist \
		${DESTDIR}${PREFIX}/bin/wlist
	${RUN} for page in ${WRKSRC}/man/*.1; do \
		${INSTALL_MAN} "$${page}" \
			${DESTDIR}${PREFIX}/${PKGMANDIR}/man1/`basename "$${page}"`; \
	done
.include "../../lang/rust/cargo.mk"
.include "../../mk/bsd.pkg.mk"
