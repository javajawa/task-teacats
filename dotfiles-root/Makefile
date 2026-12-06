#!/usr/bin/make -f

.PHONY=build clean manifest

CHANGELOG=usr/share/doc/dotfiles-root/changelog.Debian.gz

build: $(CHANGELOG)
	@true

clean:
	@rm -vf "$(CHANGELOG)"
	@-rmdir -vp "$(dir $(CHANGELOG))"

manifest:
	@true

$(CHANGELOG): ../CHANGELOG
	@mkdir -vp "$(dir $@)"
	gzip --keep "$^" --stdout >"$@"
